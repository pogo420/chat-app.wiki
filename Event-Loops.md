Pointers:
* Each thread of execution has a call stack.
* Async operations moves to webapi.
* When closed in webapi they are moved to callback queue.
* when call stack is empty, event loop moves tasks from callback queue to call stack.


What is call stack?
Scratch pad of program execution.
