# 1. Introduction

# 2. `parallel` directive

In a simple case, only `__kmpc_fork_call()` will be used to transform `parallel` directive. The function declaration is:

```c
void __kmpc_fork_call(ident_t *loc, kmp_int32 argc, kmpc_micro microtask, ...)
```

`ident_t` is the informatio of source location. It's defined in [`kmp.h`](https://github.com/llvm/llvm-project/blob/release/10.x/openmp/runtime/src/kmp.h).

```c
typedef struct ident {
  kmp_int32 reserved_1; // for Fortran
  kmp_int32 flags; // KMP_IDENT_xxx flags; KMP_IDENT_KMPC identifies this union member  */
  kmp_int32 reserved_2; // for Fortran
  kmp_int32 reserved_3; // for Fortran
  char const *psource; /**< String describing the source location.
                       The string is composed of semi-colon separated fields
                       which describe the source file, the function and a pair
                       of line numbers that delimit the construct. */
} ident_t;
```

For now, we only need to take care two attributes `kmp_int32 flags` and `char const *psource`.
`char const *psource` is the actual source location, such as `";parallel.c;main;7;1;;\00"`.
To get the full debugging information including the source location above, the flag `-O0 -g` has to be used for compilation.
Otherwise, it will always use `";unknown;unknown;0;0;;\00"` for this attribute.

#### Decision to pass source location info to KMP: 
It seems NULL is safe to pass to KMP runtime without problem. So if no `-O0 -g` is used, pass NULL. If those flags are used in the compiler, we pass the full and useful info such as `";parallel.c;main;7;1;;\00"`



```c
#pragma omp parallel
{
  int id = omp_get_thread_num();
  int num_threads = omp_get_num_threads();
  printf("Hello World from thread %d of %d!\n", id, num_threads);
}
```


# 3. `shared` clause

By default, any variables used in the `parallel` region but declared in advance are considered in the `shared` clause.
Those unspecified variables and the ones specified in the `shared` clause are passed as pointers to the outlined function.

```c
int i = 100, j = 200;
#pragma omp parallel shared(i)
{
  printf("i = %d, j = %d\n", i, j); // print i = 100 or 1, j = 200 or 2
  i = 1;
  j = 2;
}
printf("i = %d, j = %d\n", i, j); // print i = 1, j = 2
```

In the example above, both `i` and `j` are shared between threads in the `parallel` region. After the execution, `i = 1` and `j = 2` in the caller function.

```c
void outlined_function(int* i, int* j)
{
  printf("i = %d, j = %d\n", *i, *j); // print i = 100, j = 200 or 2
  *i = 1;
  *j = 2;
}
```

In LLVM runtime, pointers to `i` and `j` are passed to the outlined function.

# 4. `firstprivate` clause

Any variables specified in the `firstprivate` clause are initialized with the value in the caller function. Each thread in the `parallel` region has its own private copy.

```c
int i = 100, j = 200;
#pragma omp parallel firstprivate(i)
{
  printf("i = %d, j = %d\n", i, j); // print i = 100, j = 200 or 2
  i = 1;
  j = 2;
}
printf("i = %d, j = %d\n", i, j); // print i = 100, j = 2
```
In the example above, only `j` is shared between threads in the `parallel` region and `i` is a private variable that does not affect the original `i` in the caller function. After the execution, `i = 100` and `j = 2` in the caller function.

```c
void outlined_function(int* i, int* j)
{
  int __i = *i;
  printf("i = %d, j = %d\n", __i, *j); // print i = 100, j = 200 or 2
  __i = 1;
  *j = 2;
}
```

In LLVM runtime, pointers to `i` and `j` are passed to the outlined function. But in the outlined function, another copy of `i` will be created and used. The pointer to `i` is only used for passing the value.

# 5. `private` clause

Any variables specified in the `private` clause have unknown initial values (mostly 0, but not guaranteed). Each thread in the `parallel` region has its own private copy.

```c
int i = 100, j = 200;
#pragma omp parallel private(i)
{
  printf("i = %d, j = %d\n", i, j); // print i = random value (0, 2, 6, 32768, ...), j = 200 or 2
  i = 1;
  j = 2;
}
printf("i = %d, j = %d\n", i, j); // print i = 100, j = 2
```
In the example above, only `j` is shared between threads in the `parallel` region and `i` is a private variable that does not affect the original `i` in the caller function. After the execution, `i = 100` and `j = 2` in the caller function.

```c
void outlined_function(int* j)
{
  int __i;
  printf("i = %d, j = %d\n", __i, *j); // print i = 100, j = 200 or 2
  __i = 1;
  *j = 2;
}
```

In LLVM runtime, only the pointer to `j` is passed to the outlined function. The variable `i` will be declared inside the outlined function.

# 6. `if` clause
If it is false, ideally, the program just executes the original code, not the outlined function. But the way clang does it by executing the outlined function have some good reason such that the same code is duplicated and double the sizes of that part. It also simplify the transformation, for example. 

```
#pragma omp parallel if (truefalse) ...
{
#pragma omp for

#pragma omp for

#pragma omp target 

} 
```
In this case, if the if clause is evaluated to be false, we do not need to transform the two `omp for`, but still need to do the `omp target`. 


# 7. `num_threads` clause



# 8. `default` clause
Latest OpenMP standards allows for `default (shared|private|none)`, so default clause should be processed before the private and shared clause and the analysis of the variables used in the parallel body. 


# 9. `copyin` clause



# 10. `proc_bind` clause




# 11. `reduction` clause




# 12. `allocate` clause