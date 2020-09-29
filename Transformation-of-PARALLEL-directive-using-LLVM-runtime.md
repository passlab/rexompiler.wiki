# 1. Introduction

# 2. `parallel` directive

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