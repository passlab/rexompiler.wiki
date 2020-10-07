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
If it is false, ideally, the program just executes the original code, not the outlined function. But the way clang does it by executing the outlined function has some good reason such that the same code is duplicated and double the sizes of that part. It also simplifies the transformation, for example. 

```
#pragma omp parallel if (truefalse) ...
{
#pragma omp for

#pragma omp for

#pragma omp target 

} 
```
In this case, if the `if` clause is evaluated to be false, we do not need to transform the two `omp for`, but still need to do the `omp target`. 

Currently, we always create the outlining function. If the specified condition is true, `__kmpc_fork_call` is used. Otherwise, the outlining function is called directly.

```c
int main(void) {
  int i=0;
#pragma omp parallel if(i==0)
  {
    printf("Mutual exclusive output 1.\n");
  }
  return 0;
}
```

```c
void outlined_function_11(int* global_id, int* bound_id) {

    printf("Mutual exclusive output 1.\n");
}

int main(void) {
  int i = 0;

  if (i == 0) {
      __kmpc_fork_call(NULL, 0, outlined_function_11);
  } else {
      outlined_function_11(NULL, NULL);
  };

  return 0;
}
```


# 7. `num_threads` clause

In LLVM, to set up the number of threads, the global id of current thread, which will spawn shortly, need to be retrieved first. Then the number of threads can be set for this particular parent thread.

```c
int main(void) {
#pragma omp parallel num_threads(3)
  {
    printf("Mutual exclusive output 1.\n");
  }

  return 0;
}
```

```c
void outlined_function_8(int* global_id, int* bound_id) {
    printf("Mutual exclusive output 1.\n");
}

The `NULL` in the transformed code is the source location. Unless the DEBUG mode is enabled in Clang/LLVM, the actual information won't be stored. 

int main(void) {

    int global_id = __kmpc_global_thread_num(NULL);
    __kmpc_push_num_threads(NULL, global_id, 3);
    __kmpc_fork_call(NULL, 0, outlined_function_8);

  return 0;
}
```


# 8. `default` clause

The Latest OpenMP standard allows for `default (shared|private|none)`, so `default` clause should be processed before the `private` and `shared` clause and the analysis of the variables used in the parallel body. 


# 9. `copyin` clause

This clause works together with `threadprivate` directive, which has not been addressed yet. In LLVM IR, `copyin` clause doesn't invlove specific runtime function calls. Instead, it inserts a stage copying the specified variable from a global address to all the threads but the master thread.
After this stage, the code in the function is executed as usual.

# 10. `proc_bind` clause




# 11. `reduction` clause

In LLVM, the implementaion of `reduction` clause requires a separated reduce function and data structure of lock, which involves `critical` functions.
In ROSE, the impementation is more straight-forward. After main body of outlining function, XOMP atomic start and end function are attached to wrap the reduce operation. We can use the corresponding function in LLVM runtime instead.

```c
int main(void) {
  int i =100, sum=100;
  int thread_num;
#pragma omp parallel reduction(+:sum)
  {
    sum += i;
  }
  printf("reduction: sum =%d\n", sum);

  sum = 100;
#pragma omp parallel private(sum)
  {
    sum += i;
  }
  printf("private: sum =%d\n", sum);

  return 0;
}
```

```c
void outlined_function_9(int* global_id, int* bound_id, int* sum, int i) {

    int __reduction_sum = 0;
    __reduction_sum += i;

    __kmpc_atomic_start();
    *sum += __reduction_sum;
    __kmpc_atomic_end();
}

void outlined_function_16(int* global_id, int* bound_id, int sum, int i) {

    sum += i;
}

int main(void) {
  int i = 100, sum = 100;

  __kmpc_fork_call(NULL, 2, outlined_function_9, &sum, i);
  printf("reduction: sum = %d\n", sum);

  sum = 100;

  __kmpc_fork_call(NULL, 2, outlined_function_16, sum, i);
  printf("private: sum = %d\n", sum);

  return 0;
}
```
For reduction, the portable approach that encloses the reduction operation with atomic_start/end should be just 
using heavy mutex lock guarding the reduction region as a critical section. Optimized approach could be let compiler to determine the reduction variable type and use architecture-specific atomic instructions/lock/intrinsics to do that. Check https://gcc.gnu.org/onlinedocs/gcc/_005f_005fatomic-Builtins.html. 


# 12. `allocate` clause