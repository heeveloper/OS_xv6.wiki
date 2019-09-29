# MLFQ and Stride scheduling

> Operating System project#2


## Table of Contents

1. [Original xv6](#1. Original xv6) <br>
  1.1. [System routine](#1.1. System routine) <br>
  1.2. [Scheduler](#1.2. Scheduler)
2. [MLFQ and Stride scheduling](#2. MLFQ and Strid scheduling) <br>
  2.1. [Overall flowchart](#2.1. Overall flowchart) <br>
  2.2. [Stride scheduling](#2.3. Stride scheduling) <br>
  2.3. [MLFQ scheduling](#2.2. MLFQ scheduling) <br>
3. [Data structure](#3. Data structure) <br>
  3.1. [Process structure](#3.1. proc structure) <br>
  3.2. [Process create](#Allocproc) <br>
  3.3. [Process termination](#Exit) <br>
  3.4. [Time quantum](#Time quantum) <br>
4. [Syscalls](#Syscalls) <br>
  4.1. [yield](#yield) <br>
  4.2. [getlev](#getlev) <br>
  4.3. [set_cpu_share](#set_cpu_share) <br>
5. [Results](#Results) <br>
  
<br>



## 1. Original xv6

---

### 1.1. System routine

Modern operating systems support running processes more than the number of processors simultaneously. **CPU virtualization** is to provide each process with the illusion that it has its own CPU. A common approach to achieve CPU virtualization is by multiplexing (time- sharing) the processes onto the hardware processors. <br>
Xv6 implements multiplexing by using the standard mechanism of **context switching**.

> ![image](/uploads/9b98db411449c12d3870c9b44af64aa7/image.png)

> In fact, when context switching occurs, there are two `swtch` between the user processes and the scheduler process.

<br>
Xv6 uses the standard technique of using the **timer interrupt handler** to drive **context switches**. The time interval between consecutive timer interrupts is called a **tick**. The default value set for the tick in xv6 is about 10ms. <br>
Thus, the overall system routine of xv6 by these mechanism is as follows.


> 1. First in `main.c`, setup required for memory allocator to work.
> ~~~c
int
main(void)
{
      // setup functions are called.
      kinit1(end, P2V(4*1024*1024)); // phys page allocator
      kvmalloc();      // kernel page table
      ...
      userinit();      // first user process
      mpmain();        // finish this processor's setup
}
> ~~~

> 2. After setup done, in `mpmain`, start the first process by calling `scheduler`
> ~~~c
// Common CPU setup code.
static void
mpmain(void)
{
      ...
      scheduler();     // start running processes
}
> ~~~

> 3. In `scheduler`, the next process is selected and context switching to the selected process from the scheduler process occurs using the `swtch` function. I'll cover it in detail later.
> 4. The selected process runs.

> 5. Timer interrupt occurs periodically.
> ~~~c
void                   
lapicinit(void)
{
          ...
          // The timer repeatedly counts down at bus frequency
          // from lapic[TICR] and then issues an interrupt.
          // If xv6 cared more about precise timekeeping,
          // TICR would be calibrated using an external time source.                              
          lapicw(TDCR,X1);                                                                       
          lapicw(TIMER, PERIODIC | (T_IRQ0 + IRQ_TIMER));
          lapicw(TICR, 10000000);   // 10ms
          ...
}
> ~~~

> 6. In `trap.c`, `yield` is called, which causes switching to the scheduler from the running process.
> ~~~c
void
trap(struct trapframe *tf){
          ...
          switch(tf->trapno){
            case T_IRQ0 + IRQ_TIMER:
              if(cpuid() == 0){
                acquire(&tickslock);
                ticks++;
                wakeup(&ticks);
                release(&tickslock);
              }
            lapiceoi();
            break;
            }
            ...
          }
          // Force process to give up CPU on clock tick.
          // If interrupts were on while locks held, would need to check nlock.
          if(myproc() && myproc()->state == RUNNING &&
             tf->trapno == T_IRQ0+IRQ_TIMER)
            yield();
          ...
}
> ~~~
> ~~~c
// Give up the CPU for one scheduling round.                                              
void
yield(void)
{   
          acquire(&ptable.lock);  //DOC: yieldlock
          myproc()->state = RUNNABLE;
          sched();
          release(&ptable.lock);
}
> ~~~
> 7. Repeat from step 3 again.

### 1.2. Scheduler

The original scheduling mechanism of xv6 is the **Round Robin(RR)** scheduling which is simply searching **RUNNABLE** process by traversing the proc array of ptable in order.
~~~c
void
scheduler(void){
...
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
        if(p->state != RUNNABLE)
          continue;
          ...
  }
...
}
~~~

Thus, this part and its related data structure should be modified to implements MLFQ and stride scheduling.

<br>

## 2. MLFQ and Stride scheduling

---

### 2.1. Overall Flowchart
Total stride processes are able to get at most 80% of CPU time. The rest 20% of CPU time should run for the MLFQ scheduling which is the default scheduling in this project. <br>
<span style="color:red">`This can be implemented by taking the entire scheduling policy as Stride scheduling and allocating its 20% share to the MLFQ process set.`</span> This is the way that real commercial virtual machines run on the local OS.

![image](/uploads/3af91e9ff590cdecd11546e281b47820/image.png)

### 2.2. Stride scheduling
There is a **object(`procs` in [3.1. Stride structure](### 3.1. Stride structure))**, which means a process or MLFQ structure. The whole scheduler is based on Stride scheduling which selects next object that has the smallest pass value among other objects. If the object is a process, just context switch occurs between this and scheduler process. And if the object is the MLFQ structure, there is one more scheduling in MLFQ. After one of these cases done, the object's pass value increments by its stride value.
~~~c
void
scheduler(void)
{
  ...

  for(;;){
    // Enable interrupts on this processor.
    sti();

    // Stride and MLFQ scheduler.

    // Get the process which has the minimum pass.
    int lowest_pass = 987654321;
    struct proc *selectedproc = 0;
    acquire(&ptable.lock);
    for(p=ptable.proc; p<&ptable.proc[NPROC]; p++){
        if(p->state != RUNNABLE)
            continue;
        if(p->isStride == FALSE)
            continue;
        if(lowest_pass > p->pass){
            lowest_pass = p->pass;
            selectedproc = p;
        }
    }

    // If there is no process in Stride scheduler,
    // or the process which has the minimum pass value is mlfq,
    // one more MLFQ scheduling is needed.
    if(selectedproc == 0 || selectedproc->pass > mlfq.pass){
      // MLFQ Section
      ...
    }
    // Just switch the selected process by Stride scheduling.
    else{
        c->proc = selectedproc;
        switchuvm(selectedproc);
        selectedproc->state = RUNNING;
        selectedproc->pass += selectedproc->stride;

        // Switch to chosen process.  It is the process's job
        // to release ptable.lock and then reacquire it
        // before jumping back to us.
        swtch(&(c->scheduler), selectedproc->context);
        switchkvm();

        // Process is done running for now.
        // It should have changed its p->state before coming back.
        c->proc = 0;

    }
    ...
  }
  ...
}
~~~

### 2.3. MLFQ scheduling
If MLFQ structure is selected as next object to run in the Stride scheduling, MLFQ scheduler selects the next process in the MLFQ in order of queue priority. After the selected process runs, its `ticks` value increments. If the `ticks` is over the its queue's time allotment, then downgrade its `level` value which means its queue level and initialize the `ticks`. And if there is a process which is on the lowest priority queue and its `ticks` is over 100, **boosting** it to the highest priority queue.

~~~c
// MLFQ scheduling below.
if(selectedproc == 0 || selectedproc->pass > mlfq.pass){
       // update mlfq pass value by its stride.
       mlfq.pass += mlfq.stride;
       if(selectedproc != 0 && mlfq.pass >= 100000000){
           for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
               if(p->isStride)
                   p->pass -= 100000000;
           }
       }
       // level 0 (highest level)
       int found = FALSE;
       for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
           if(p->state != RUNNABLE || p->isStride || p->level != 0)
               continue;

           found = TRUE;
           c->proc = p;
           p->ticks += time_quantum[p->level];
           switchuvm(p);
           p->state = RUNNING;

           swtch(&(c->scheduler), p->context);
           switchkvm();

           if(p->ticks >= time_allotment[p->level]){
               p->ticks = 0;
               p->level++;
           }
           c->proc = 0;
       }
       // level 1 (middle level)
       if(!found){
         // Similar to level 0.
         ...
       }
       // level 2 (lowest level)
       if(!found){
         // Similar to other level except priority boosting.
         ...
         // Priority Boost
         if(p->ticks >= time_allotment[p->level]){
           p->ticks = 0;
           p->level = 0;
         }
       }
       ...
 }
        
~~~

<br>

## 3. Data Structure

---

### 3.1. Process structure
Each object selected in Stride scheduling is not just a process but also a process set which is MLFQ. So there should be one more proc structure which can indicate a process and process set (MLFQ) in **proc.c**. <br>
And to follow this new scheduler policy, some additional variables need to be add in the `proc`. Rather than creating arrays to serve as queues, using a process' `level` variable can implement the MLFQ scheduler. For example, when you want to select processes at queue level 0, the scheduler selects the level 0 processes sequentially, searching the entire `ptable[NPROC]`. 

~~~c
struct proc{
  ...
  int isMLFQ;                  // If non-zero, which means MLFQ struct
  int quantum;                 // The number of Timer interrupt occured.
  int ticks;                   // Time consumed in a queue MLFQ scheduler
  int level;                   // Level of MLFQ
  int isStride;                // If zero(default), it follows MLFQ scheduler
  int share;                   // Resource proportional share.
  int stride;                  // Stride value for Stride scheduler
  int pass;                    // Pass value for Stride scheduler
}
~~~

### 3.2. Process create

When allocating a new process, initialize these additional variables.
~~~c
static struct proc*
allocproc(void)
{
  ...
  found:
  ...
  // Additional initialization.
	p->isMLFQ = FALSE;
	p->quantum = 0;
	p->ticks = 0;
	p->level = 0;
	p->isStride = FALSE;
	p->share = 0;
	p->stride = 0;
	p->pass = 0;
  ...
  return p;
}
~~~

<br>

### 3.3. Process termination

When a process terminates, these variables is initialized for next allocated processes.

~~~c
void
exit(void)
{
  struct proc *curproc = myproc();
  ...
  curproc->state = ZOMBIE;
  curproc->share = 0;
  curproc->isStride = FALSE;
  curproc->stride = 0;
  curproc->pass = 0;
  sched();
  panic("zombie exit");
}
~~~

<br>

### 3.4. Time quantum 

To follow each queue's time quantum of MLFQ scheduler, add some condition in `trap` function in **trap.c**.

~~~c 
void
trap(struct trapframe *tf)
{
  ...
  switch(tf->trapno){
  case T_IRQ0 + IRQ_TIMER:
    if(cpuid() == 0){ 
      acquire(&tickslock);
      ticks++;
      // Counts the timer interrupt occurrence
      // to follow time quantum in MLFQ scheduling.
      if(myproc() && myproc()->isStride == FALSE)
          myproc()->quantum++;
      wakeup(&ticks);
      release(&tickslock);
    }   
    lapiceoi();
    break;
    ..
  }
  ...
  if(myproc() && myproc()->state == RUNNING &&
          tf->trapno == T_IRQ0+IRQ_TIMER){
      if(myproc()->isStride == FALSE &&
              myproc()->quantum >= time_quantum[myproc()->level]){
          myproc()->quantum = 0;
          yield();
      }
      else if(myproc()->isStride){
          yield();
      }
  }
  ...
}
~~~



## 4. Syscalls

---

### 4.1. yield
Yields the cpu to the next process. It can be implemented by converting existing xv6 function `yield` to system calls.

### 4.2. getlev
Get the level of current process ready queue of MLFQ which is `level` variable of the struct `proc`. Return sone of the level of MLFQ (0/1/2).
~~~c
int
getlev(void)
{
  return myproc()->level;
}
~~~

### 4.3. set_cpu_share
Inquires to obtain cpu share(%). If the requested share is over the rest of cpu share, it return fail value(-1).
~~~c
// Wrapper function of set_cpu_share.
int
sys_set_cpu_share(void)
{ 
    int share;                 
    argint(0, &share);
    return set_cpu_share(share);
}  
~~~

~~~c
// Inquire to obtain cpu share(%).
int
set_cpu_share(int share)
{
    struct proc *p; 
    int total_share = 0;
    int lowest_pass = 987654321;
    if(share < 0){ 
        cprintf("Error : No negative share.\n");
        return -1; 
    }   

    acquire(&ptable.lock);
    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
        if(p->isStride){
            total_share += p->share;
            if(lowest_pass > p->pass)
                lowest_pass = p->pass;
        }   
    }   
    release(&ptable.lock);

    if(total_share + share > 80){

        cprintf("Error : Acceptable share(80%) exceed. %d %d\n",total_share, share);
        return -1;
    }

    myproc()->isStride = TRUE;
    myproc()->share = share;
    myproc()->stride = TOTALTICKET / share;
    myproc()->pass = (lowest_pass < mlfq.pass) ? lowest_pass : mlfq.pass;

    return share;
}
~~~
<br>

## 5. Results

---

You can see that the results are correct. <br>
In MLFQ scheduling, even though you call `yield` in the middle, all processes are behaving according to the scheduling policy as when there is no `yield`. <br>
And in Stride scheduling, the running process is selected depends on its inquired share. 
The process requesting a 40% share is about four times more frequently selected and executed than the process requesting a 10% share in the scheduler.

> ![image](/uploads/f056b77b79e7247d2832e0036a9f350d/image.png)

<br>
<br>
