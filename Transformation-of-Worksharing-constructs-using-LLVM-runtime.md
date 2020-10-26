# 1. Introduction

# 2. `for` directive

## 2.1. No `schedule` clause

If there's no `schedule` clause specified, by default the block distribution will be used for worksharing. Each thread takes a group of continuous iterations. For example, given 4 threads and 12 iterations, thread 0 takes the iterations 0, 1, 2, thread 2 takes the iterations 3, 4, 5, and so on.

```c
#pragma omp parallel for num_threads(4)
  for (int i = 0; i < 12; i++)
    printf("Thread ID: %d, Iteration: %d\n", omp_get_thread_num(), i);
```

To transform this OpenMP code, we use `__kmpc_fork_call` as usual to call the outlined function. Inside the outlined function, `__kmpc_for_static_init_4` will be used for scheduling. There are also several other similar function calls for different cases, such as `__kmpc_for_static_init_4u`.
Since it's static worksharing, we know exactly how the iterations will be distributed from the very beginning. `__kmpc_for_static_init_4` only need to be called once instead of multiple times for finding next available iterations.

```c
static void outlined_function(int *__global_tid,int *__bound_tid,void *__out_argv) {
  int p_index_;
  int p_lower_ = 0; // lower bound
  int p_upper_ = 11; // upper bound
  int __last_iter = 0;
  int __p_stride = 1;

  // 34 indicates the schedule enum for the case of default block distribution
  __kmpc_for_static_init_4(0, *__global_tid, 34, &__last_iter, &p_lower_, &p_upper_, &__p_stride, 1, 1);
  if (p_upper_ > 11) p_upper_ = 11;
  // the original loop
  for (p_index_ = p_lower_; p_index_ <= p_upper_; p_index_ += 1) {
    printf("Thread ID: %d, Iteration: %d\n",(omp_get_thread_num()),p_index_);
  }
  __kmpc_for_static_fini(0, *__global_tid);
}

__kmpc_push_num_threads(0,(__kmpc_global_thread_num(0)),4); // set up 4 omp threads
__kmpc_fork_call(0,1,outlined_function,0);
```

## 2.2. `schedule` clause with `static` modifier

When the `schedule` clause with the `static` modifier is used, each time a thread will fetch the specified number of iterations instead of all the assigned iterations.
We use the cyclic distribution as an example. Given 4 threads and 12 iterations, thread 0 takes the iterations 0, 4, 8, thread 2 takes the iterations 1, 5, 9, and so on.

```c
#pragma omp parallel for num_threads(4) schedule(static, 1)
  for (int i = 0; i < 12; i++)
    printf("Thread ID: %d, Iteration: %d\n", omp_get_thread_num(), i);
```

In this case, `__kmpc_for_static_init_4` is still called once, but the sub-loop will be called multiple times since the assigned iterations are fetched in one round.

```c
static void outlined_function(int *__global_tid,int *__bound_tid,void *__out_argv) {
  int p_index_;
  int p_lower_ = 0; // lower bound
  int p_upper_ = 11; // upper bound
  int __last_iter = 0;
  int __p_stride = 1;

  // 33 indicates the schedule enum for the case of cyclic distribution
  __kmpc_for_static_init_4(0, *__global_tid, 33, &__last_iter, &p_lower_, &p_upper_, &__p_stride, 1, 1);
  while (p_lower_ <= p_upper_) {
    if (p_upper_ > 11) p_upper_ = 11;
    for (p_index_ = p_lower_; p_index_ <= p_upper_; p_index_ += 1) {
      printf("Thread ID: %d, Iteration: %d\n",(omp_get_thread_num()),p_index_);
    }
    p_upper_ += __p_stride;
    p_lower_ += __p_stride;
  }
  __kmpc_for_static_fini(0, *__global_tid);
}

__kmpc_push_num_threads(0,(__kmpc_global_thread_num(0)),4); // set up 4 omp threads
__kmpc_fork_call(0,1,outlined_function,0);
```

In this case, a while loop is used to control the iteration fetching until all the assigned iterations are executed.


## 2.3. `schedule` clause with `dynamic` modifier


## 2.4. `collapse` clause