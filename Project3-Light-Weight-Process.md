# Light-weight Process

> Operating System project#3


## Table of Contents

> 1. Process and Thread <br>
> 2. POSIX thread <br>
> 2.1. int pthread_create <br>
> 2.2. int pthread_join <br>
> 2.3. void pthread_exit <br>
> 3. Design Basic LWP Operations for xv6 <br>
> 3.1. LWP variables <br>
> 3.2. Common processing <br>
> 3.3. thread_create <br>
> 3.4. thread_exit <br>
> 3.5. thread_join <br>
> 4. Interaction with other services in xv6 <br>
> 4.1. Exit <br>
> 4.2. Fork <br>
> 4.3. Exec <br>
> 4.4. Sbrk <br>
> 4.5. Kill <br>
> 4.6. Pipe <br>
> 4.7. Sleep <br>
> 4.8. Interaction with the schedulers <br>
> 5. Result

<br>
<br>

## 1. Process and Thread

---

Both processes and threads are independent sequences of execution. <br>
The typical difference is that <span style="color:red">threads (of the same process) run in a **shared memory space**,</span> while processes run in separate memory spaces. <br>
<br>
The reason that multiple processes can run at the same time is because the processes divide the allocation time of the CPU.<br>
Therefore, the process that gets the CPU allocation time comes up to main memory, and the process that was previously executed must come down from memory.<br>
This mechanism is called **context switching**. <br>
<br>
Managing a process is an expensive task in terms of memory and time allocation for an operating system.
<br>
However when a thread is to be created, only the **stack memory space is kept independent**, and the remaining memory areas are generally shared. <br>
Threads do not have a context switching process. <br>
However, compared to context switching of a process, the process is relatively **simple**. <br>
If you look at the memory alone, you can keep the stack space independent, so you only need to free some memory from main memory. <br>

> Even if we compare only the creation time of the process and the thread, the time that the thread is created is about twenty times to a hundred times faster than the process generation time.

<br>
In other words, thread is a **light-weight process** that overcomes some of the disadvantages of having the advantages of a process. <br>

<br>

## 2. POSIX thread

---

### 2.1. int pthread_create

`int pthread_create(pthread_t *thread, const pthread_attr_t *attr,
          void *(*start_routine)(void *),void *arg)`


Used for thread creation.

> 1. The <span style="color:red">`thread`</span> is the thread identifier that is used to identify the thread that was created when the thread was successfully created.
> 2. The <span style="color:red">`attr`</span> is used to specify thread characteristics, and NULL to use the default thread properties.
> 3. The <span style="color:red">`start_routine`</span> is a branching function to execute.
> 4. The <span style="color:red">`arg`</span>, is the argument of the thread function.

### 2.2. int pthread_join

`int pthread_join(pthread_t thread, void **thread_return)`

Waits for the given thread to terminate.

> 1. The <span style="color:red">`thread`</span> is the thread identifier to join.
> 2. The <span style="color:red">`thread_return`</span> is the thread's return value.
If thread_return is not NULL, the pointer can be used to get the thread return value.

### 2.3. void pthread_exit

`void pthread_exit(void *ret_val);`

used to terminate the currently executing thread

> The <span style="color:red">`ret_ptr`</span> can be used by other threads that call pthread_join. <br>
> The thread that called `pthread_join` will block until the thread specified in the first argument is terminated. <br>
> That is, if thread A throws `pthread_join` on thread B, thread A waits until thread B terminates. `ret_ptr` fills the specified thread as it exits. <br>
> The value of `ret_ptr` according to how the thread is terminated is:
> 1. If returned from the start routine: The return code is filled.
> 2. If pthread_cancel is called on another thread: rval_ptr points to PTHREAD_CANCELED.
> 3. When pthread_exit is called: pthread_exit is filled with the argument.

<br>

## 3. Design Basic LWP Operations for xv6

---

### 3.1. LWP variables
Define new variables for thread behavior in `proc` structure. By using these variables, the proc structure is separated into process(main thread) and LWP.
~~~c
thread_t tid;
int num_of_threads;          // Variable only process has which means the number of threads of the process.
                              // (tid == 0 && num_of_threads == 0) process
                              // (tid == 0 && num_of_threads != 0) main thread
                              // (tid != 0 && num_of_threads == 0) normal thread
int sum_of_threads;          // Total number of threads created.
void *retval;                // Return value in thread.
~~~

And to prevent data race when multiple threads access their common process, define a new global spinlock for the process.
~~~c
// Lock used to prevent racing when threads approached their common parent.
struct spinlock processlock;
~~~

 LWP's stack memory extends the size of the parent's parent process via the allocuvm function and utilizes the address space.

### 3.2. Common processing
All LWP operations are registered as a **system call** and have wrapper functions in the `sysproc.c`

### 3.2. thread_create

`thread_create()` is a combination of `fork()` and `exec()`. It makes a LWP by copying a master thread but does not make any new address space. It also changes **eip** register to run the given function on a LWP.
<br>
A LWP is a process that uses a same address space with its master thread. Threads are considered as a process by being placed in the array of `ptable.proc`. Its implementation could be easy if LWPs have a separate stack. I will give a separate stack space to every LWPs using `allocuvm()`.

### 3.3. thread_exit

A thread dies when it calls `thread_exit()`. The codes are same with `exit()` except that it saves return value of a thread at `retval` in `struct proc`. This value is received by `thread_join()`.

### 3.4. thread_join

`thread_join()` is similar to `wait()`. A master thread calling `thread_join` waits end of its threads and clear the resources of them. It takes the return value `retval` which is saved in `proc` and saves it at the arguemnt `retval` of `thread_join()`.
<br>
If a zombie thread is not found, `thread_join()` calls `sleep()` to wait until its thread calls `thread_exit()` . And then when a thread dies, it calls `wakeup()`.

<br>

## 4. Interaction with other services in xv6

---

### 4.1. Exit
There are three cases where the `exit()` occurs.
1. `exit` is called by a **process**, and it has **no LWPs**.
> This is the same as the previous xv6 `exit()`.

2. `exit` is called by a **process**, and it has **LWPs**.
> These LWP childs' resources should also be cleared(close open files, release stack memory and kstack) and its `proc struct` also be initialized as `UNUSED` state. And after clear all of them, the main thread(process) reduce its memory size allocated for them with setting its state as `ZOMBIE`.

3. `exit` is called by a **LWP**.
> The caller LWP and it's LWP siblings are cleared through the caller's parent process. After then, the caller's parent close the open files with changing its status to `ZOMBIE` and enter the `sched()`.

### 4.2. Fork
When `fork()` is called by LWP, its child is a normal process of LWP. Thus its termination is handled as a normal process in  `exit()`. The parent LWP waits for this child process by `wait()`. And the LWP will be terminated normally through `thread_exit()`.

### 4.3. Exec
exec.c should be modified to following this design. Since LWPs share pgdir, when `exec` is called by LWP, its sibling LWP should be killed without releasing the oldpgdir. In other words, all LWPs are cleaned up so that the image of another program can be loaded and executed normally in one LWP.

### 4.4. Sbrk
It adjusts the memory size by `allocuvm()` or `deallocuvm()` through `growproc` in proc.c. Thus `growproc` is modified to deal with the case when LWP calls `sbrk()`. Since LWP's stack memory is placed its parent(process) memory through `allocuvm`, adjusting memory size of LWP means adjusting momory size of LWP's parent(processs). I give a space which is allocated by `allocuvm()` to threads for stack space. It uses `proc->sz` as the base, and its size is **2 * PGSIZE(which is defined as 4096)**. By giving free space between thead stacks, it can prevent the trap errors such as page fault.

### 4.5. Kill
As you can see the `kill` process, when a process or LWP calls `kill()`, it is processed in the `trap()` in the trap.c. If a process's kill variable is set to 1, `trap()` calls `exit()`.
Thus the kill mechanism also can be processed in the `exit()`. I did it through the one case(**3rd else statement : exit is called by a LWP.**) of `exit()`.

### 4.6. Pipe
All LWPs must share a pipe and when reading or writing and data should be synchronized and not be duplicated. It seems that when multiple threads access the common file, preventing racing is needed. I defined a new process lock and it only works when a new thread gets the copy of opened file's information from its parent in `thread_create()`.

### 4.7. Sleep
It works well without any change. Because the exceptional case is handled in the `exit()`. The case is that the parent process of LWP dies during LWP sleeping. The remain LWPs are processsed in **the 2nd else if statement** in `exit()`.

### 4.8. Interaction with the schedulers
Basically, threads inherit the scheduling characteristics of the parent process when they are created. However, **if the parent has a share before** or **if the LWP calls `set_cpu_share()` after creating**, it must be handled separately.

1. Parent process has a share and then a thread created after.
> When the LWP is being created in the `thread_create()`, the parent's existing share would be distributed with its child LWPs. And each process and LWP get their stride from its share, and the new created LWP get its pass value as same as its parent's one.

2. A LWP calls set_cpu_share() after it created
> When the LWP calls `set_cpu_share()`, I set that the only caller LWP can get the requested share. Because in this design, LWP is considered as a kind of process, the LWP can behaves like any other processor having a share.

<br>

## 5. Results

---

#### 5.1. Interaction with other services and scheduler of xv6

> ![image|512x397](https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2012004203/uploads/84dc1a8e9f1f8e9aef736c83792be287/image.png)
> ![image|512x397](https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2012004203/uploads/0e2dedcef3950a6788f3ebaf14364b7d/image.png)
#### 5.2. Thread fork 

> ![](https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2012004203/uploads/495459d0e51faa48ab9b29a42a928b8d/image.png)

---
---