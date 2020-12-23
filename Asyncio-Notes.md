Pointers:
- When we use asyncio's start_server, For every connected client, callback `coroutine` is scheduled.
- User specific data structures must be defined in callback `couroutine`.
- Use global variables, when those are common to all the users.
- create_task -> when we want to run the `coroutine` in background(concurrent)
- await <awaitable>: It halts the execution of the residing `coroutine` and it frees the call stack Till we get the value of awitable.Coroutine is loaded again into call stack when value of awaitable is available.