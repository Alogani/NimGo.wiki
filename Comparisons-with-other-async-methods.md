Comparaison n'est pas raison


### Is it more efficient than async/await ?
Stackful coroutines on which NimGo is based are not more efficient than async/await. It is likely to be a bit slower and consume more memory than async/await. For most typical use cases, the performance difference will be negligible. However, for highly demanding scenarios like managing thousands of concurrent socket connections, you may notice a more significant impact.

Because NimGo will be transformed into a multithreaded library, it will be faster in future at the cost of more resource usage.

### Is it more efficient than Os threads ?

It depends on the task:
- For I/O-bound tasks, async/await-based concurrency (e.g., std/asyncdispatch or NimGo) are generally faster, as they can wait for multiple I/O events at the same time without the overhead of managing multiple threads.
- For CPU-bound computation tasks, threads are generally faster than single-threaded async libraries, as they can leverage parallel execution across multiple CPU cores to speed up the code.

Additionally, threads have a higher context switch cost compared to Coroutines, requires a more careful handling of deadlocks, of synchronization, and have constraints when moving memory around. However, threads and NimGo can be used together.

Because NimGo will be transformed into a multithreaded library, it will be both fast and efficient for both CPU bound task and IO bound task in future releases.

### How does it compare with CPS ?

CPS (Continuation Passing Style) is not a specific I/O library, but rather a programming paradigm. It provides a way to structure code using continuations, which can enable concurrency through a technique called stackless coroutines.

Compared to the other async approach CPS with stackless coroutines offer some advantages:
- They can be more efficient in terms of memory usage and control flow.
- They provide fine-grained control over the data flow and execution.
- They may be better suited for certain use cases like compilers.

However, CPS and stackless coroutines also have some drawbacks:
- They are more complex and verbose to use compared to callback-based approaches.
- They can be less intuitive and harder to integrate with existing synchronous codebases.

It's important to note that the traditional async/await syntax in Nim is also a form of stackless coroutines, although implemented way differently. Instead NimGo choose to rely on stackful coroutines (also called green threads).

You can see https://github.com/nim-works/cps for more details. It also seems to exists an I/O library built on continuation [nim-sys](https://github.com/alaviss/nim-sys)