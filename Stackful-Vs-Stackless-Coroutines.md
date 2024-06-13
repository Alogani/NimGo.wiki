Coroutines are a way to have multiple tasks running within a single thread of execution. They allow you to pause a task, save its state, and then resume it later. NimGo use them internally and more precisely stackful coroutines.

**Stackful Coroutines:**
- These coroutines have their own call stack, which is managed by the coroutine library.
- When a stackful coroutine is paused, its entire call stack is saved, so it can resume exactly where it left off.
- This gives you more flexibility and control, but it also uses more memory and requires more work to manage the call stack.

**Stackless Coroutines:**
- These coroutines don't have their own call stack. Instead, they use the existing call stack of the underlying thread.
- When a stackless coroutine is paused, it simply yields control back to the calling code, without saving any call stack information.
- This is more lightweight and efficient, but it also means you have less control over the flow of execution, and you can't easily handle complex function calls or recursion.

In the case of NimGo, the library uses stackful coroutines, which provide more power and flexibility, but also require more careful management. The lower-level modules expose the details of the stackful coroutines, while the higher-level modules abstract away the complexity for most users.