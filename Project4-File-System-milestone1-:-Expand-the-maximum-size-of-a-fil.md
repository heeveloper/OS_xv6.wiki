# File System

> Operating System project#4

## Table of Contents

1. Expand the maximum size of a file <br>
2. Design <br>
3. Implemtation <br>
  3.1. Data structure <br>
  3.2. bmap <br>
  3.3. itrunc <br>
4. Results <br>

<br><br>

## 1. Expand the maximum size of a file

---

The existing xv6 file system's inode can accommodate up to (12 + 128) x 512 Bytes size of file per inode by providing an indirect pointer. <br>
If a file larger than this size is managed by a single inode, more leveling is required by creating a double or triple indirect pointer in addition to the current single indirected file system.
<br>

> ![](https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2012004203/uploads/4395a2a58109d5134afc084a997bdea4/image.png)
> File system inode strucutre

<br><br>

## 2. Design

---

As you can see in the figure below, we need a data structure of more layered blocks. <br>
Double and triple pointer can be implemented like existing indirect pointer methods in mapping section. <br>
Therefore, you can add this part in `bmap()` mapping the block of inode pointing to the actual disk block and `irunc()` removing the mapped inode.

<br>

> ![](https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2012004203/uploads/b29ca2991afb6e3461a5ec59a0cacf40/image.png)
> xv6 File system inode strucutre


<br><br>

## 3. Implemtation

---

#### 3.1. Data structure

* param.h <br>
For this milestone, restrict allowable file size,`FSSIZE` smaller than the file size that can be actually accommodated for preventing an image file(**fs.img**) of an unnecessarily large size being generated.

~~~c
#define FSSIZE       40000  // size of file system in blocks
~~~

<br>

* fs.h <br>
Change the number of direct pointers from 12 to 10 and set the remain addresses to the double indirect pointer and the triple indirect pointer. And define its relevant size value. As a result, `inode` has **10 direct pointers and 3 indirect pointers**.

~~~c
#define NDIRECT 10
#define NINDIRECT (BSIZE / sizeof(uint))
#define NDBINDIRECT (NINDIRECT * NINDIRECT)
#define NTRINDIRECT (NDBINDIRECT * NINDIRECT)
#define MAXFILE (NDIRECT + NINDIRECT + NDBINDIRECT + NTRINDIRECT)

...
// On-disk inode structure
struct dinode{
  ...
  uint addrs[NDIRECT + 3];    // Data block address
}
~~~

<br>

* file.h <br>
Reflect the changed data structure in the `inode` struct.

~~~c
// in-memory copy of an inode
struct inode{
  ...
  uint addrs[NDIRECT + 3];
}
~~~

<br>
<br>

#### 3.2. bmap( )

~~~c
bmap(){
  // 'bn' means 'block number'
  if(bn < NDIRECT) {
    // when bn is an acceptable size with NDIRECT.
  }
  if(bn < NINDIRECT) {
    // when bn is an acceptable size with NINDIRECT.
  }
  if(bn < NDBINDIRECT) {
    // when bn is an acceptable size with NDBINDIRECT.
  }
  if(bn < NTRINDIRECT){
    // when bn is an acceptable size with NTRINDIRECT.
  }
}
~~~

If the block number is larger than NDIRECT, traversing the link of data blocks is needed. If the forwarding data block is not yet allocated, it needs to be allocated newly using `balloc()`. And then forward the newly allocated data block. And return final data block's address.

<br><br>

#### 3.3. itrunc( )

Itruncate deallocates all blocks in inode and reset the size to 0. Firstly the direct block is disconnected and set to 0, and in the same way the upper indirect blocks of this block are sequentially terminated.

~~~c
itrunc(){
  // bfree() for all direct pointer.
  for(every direct pointer) {
      bfree();
  }

  if(indirect pointer is not NULL){
    // call bread() to get direct pointers.
    bread();
    for(every direct pointer in the array) {
      bfree();
    }
  }

  if(double indirect pointer is not NULL){
    // call bread() to get indirect pointers.
    bread();
    for(every indirect pointer in the array) {
      if(indirect pointer is not NULL) {
        // call bread() to get direct pointers.
        bread();
        for(every direct pointer in the array) {
          bfree();
        }
      }
    }
  }

  if(triple indirect pointer is not NULL){
    // call bread() to get double indirect pointers.
    bread();
    for(every double indirect pointer in the array) {
      ...
    }
  }

}
~~~

<br><br>

## 4. Results

---

It passed the huge file test program that tests for creating a 16MB file and reading the created file and the stress that writes 16MB file and delete it for 4 times.

<br><br>

---
