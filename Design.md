## Introduction

This is the top-level design document for CodeSwitch. It divides the virtual machine into subsystems and lists the requirements for each subsystem. This document attempts to identify and solve design problems to avoid the need for major changes in the future. It does not get into detail about the implementation of individual classes and methods.

## Packages

## Definitions

## Types

## Byte code

## Concurrency

CodeSwitch must provide multi-threaded execution to languages in supports in order to satisfy language requirements and in order to take full advantage of processor resources. CodeSwitch will provide concurrency with two models: traditional threads that are managed directly by the running program, and "green threads", a thread pool managed by CodeSwitch itself that the running program can execute tasks on.

### Program-managed threads

CodeSwitch must let programs it executes create, run, and destroy threads. Many languages expose threads directly in their standard libraries (e.g., C#, Java). While it's possible to implement language threads as "green" threads in the internal thread pool, this will likely break expectations: it may be very difficult to interoperate with native libraries that expect code to be executed on specific threads (because TLS).

### Thread pool

Some languages provide concurrency primitives without explicitly exposing threads to the programmer (e.g., Go). To support these languages, CodeSwitch will provide an internal pool of worker threads. This will largely be modeled on Go's runtime.

The number of worker threads in the pool may fluctuate, but in order to avoid excessive contention, it will be capped to a configurable number that will default to the number of physical cores available. The number of directly managed threads used by the program may also count toward this cap, limiting the number of generic workers.

CodeSwitch will track when a worker thread makes a potentially blocking call (e.g., receiving data from the network). When a thread is blocked, it will no longer count toward to the cap on worker threads, and additional workers may be created.

Each worker will have a queue of ready tasks to execute. New tasks may be added to queue by the running program. Languages may have primitives for queuing tasks (for example, the `go` statement in Go), but tasks may be queued implicitly as well, for example by signaling a semaphore that a task was waiting on. When a task is no longer runnable (because it completed or suspended), the worker executes the next task in the queue.

There will also be a global queue of ready tasks. Tasks may be added to the global queue when there is no scheduling advantage to executing on a specific worker.

When a worker runs out of tasks in its ready queue, it may move some tasks from the global ready queue to its own ready queue. If the global ready queue is also empty, it may move tasks from another worker's ready queue. If there are no tasks to execute, the worker becomes idle. When a worker is idle for a configurable period of time, the worker thread may be released.

### Tasks

A task is the execution state needed by a worker thread. For tasks that haven't started yet, this may include a function to call and arguments. For tasks that are running or suspended, this will include a stack and other saved execution state.

## Memory

The memory management system is responsible for allocating memory and reclaiming unused memory.

In general, it's easy to build a simple heap and garbage collector that work, but it's hard to build something that works well. Lots of measurements are needed on real world code, which doesn't exist for CodeSwitch. For now, we'll start out with something simple.

### Heap

Programs allocate memory on the heap when the size of an allocation is unpredictable or when the lifetime of the allocation doesn't match the lifetime of a stack frame.

The CodeSwitch heap is organized in *chunks*, which are aligned, fixed-size regions of memory allocated using `mmap` or something similar. A chunk comprises a header with some bookkeeping information, a marking bitmap, and memory to be allocated. Chunk alignment is important: it must be possible to mask off the low bits of an address to find the chunk header.

The chunk header contains at least the following:

* Approximate count of free / used bytes on the chunk.
* Pointer to the head of the free list.
* List of addresses of pointers from other chunks to this chunk. 

The marking bitmap is used during garbage collection. Each bit corresponds to an 8-byte aligned address in the allocated region. When the garbage collector identifies a live pointer to the allocated region, it sets the corresponding bit to prevent that memory from being reused later.

The allocated region can be thought of as a set of objects stored contiguously in memory. Objects must be aligned to 8 bytes because a bit in the marking bitmap must correspond to the beginning of an object.

### Garbage collection

### Stacks

## Execution

## Optimization

## Tracing and debugging

## Embedding