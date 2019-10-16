# File System

> Operating System project#5


## Table of Contents

1. Design <br>
2. Implementation <br>
  2.1. pwrite <br>
  2.2. pread <br>
3. Results) <br>

<br>

## 1. Design

---

I referenced `filewrite()` and `fileread()` to implement two system calls, `pwrite` and `pread`. The two pairs of functions are identical except that the last ones take the **offset** of the file as an argument. Therefore, it can be implemented by setting the offset to be input as argument in `writei` or `readi` to the offset received as argument.

~~~c
// Write data to inode.
// Caller must hold ip->lock.
int writei(struct inode *ip, char *src, uint off, uint n)

// Read data from inode.
// Caller must hold ip->lock.
int readi(struct inode *ip, char *dst, uint off, uint n)
~~~

<br>
<br>

## 2. Implementation

---

#### 2.1. pwrite

Let's assume a multi-threaded situation. When multiple threads access a file at the same time, if you move the file offset through `f-> off` without any extra processing, a race occurs. Therefore, each thread must have its **own local offset variable** which is not shared and access a file using it. <br>

Also, if the offset you are trying to access is larger than the size of the file, you should extend the existing file size to at least **offset + n**.

~~~c
int
pwrite(struct file *f, char *addr, int n, int off){
  ...
  if(f->type == FD_INODE){
    // Expand if the off is larger than the file size.
    while(f->ip->size < off + n){
      char tmp[1000] = {' ', };
      filewrite(f, tmp, sizeof(tmp));
    }
    ...
    // Define a local offset variable which is not shared.
    int local_off = off;
    while(i < n){
      ...
      begin_op();
      ilock(f->ip);
      if((r = writei(f->ip, addr + i, local_off, n1)) > 0)
        local_off += r;
      iunlock(f->ip);
      end_op();
      ...
    }
    ...
  }
  ...     
}
~~~

<br>

#### 2.2. pread

Unlike `pwrite`, `pread` reads data to the buffer without dividing the data several times. All you have to do is replace the offset(=0) used in `readi` in `fileread` with the **offset** given as the argument. This is possible without any processing because `pread` just read data causing any updates on the file.

~~~c
int
pread(struct file *f, char *addr, int n, int off){
  int r;

  if(f->readable == 0)
    return -1;
  ...
  if(f->type == FD_INODE){
    ilock(f->ip);
    r = readi(f->ip, addr, off, n);
    iunlock(f->ip);
    return r;
  }
  panic("pread");
}
~~~

<br>
<br>

## 3. Results

---

In a multi-threaded environment (20 threads), I have successfully passed a test that reads and writes a same file simultaneously at different offsets.

> ![](https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2012004203/uploads/835918c1b0aac6341c512f6c98f663e4/image.png)

 
