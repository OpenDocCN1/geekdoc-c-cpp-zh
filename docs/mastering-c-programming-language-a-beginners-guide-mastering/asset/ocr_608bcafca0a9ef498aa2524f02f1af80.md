be ready or can be finished synchronously). If the result is false when contextually transformed to bool, then.

The coroutine has been halted (its coroutine state is populated with local variables and current suspension point).

The current coroutine's handle is called Handle, and awaiter.await_suspend(handle) is invoked. The suspended coroutine state is visible via that handle inside that function, and it's up to this function to schedule it to restart on some executor or be destroyed (returning false counts as scheduling).

+   - Otherwise, control is instantly given to the current coroutine's caller/resumer if await suspend returns void (this coroutine stays suspended).
+   - The value true restores control to the current coroutine's caller/resumer if await suspend returns bool, whereas the value false resumes it.
+   - If await suspend delivers a coroutine handle for another coroutine, it is resumed (through a call to handle.resume()).

Finally, awaiter.await_resume() is invoked, and the result is the co_await expr expression's result.

The resume point is immediately before the call to awaiter.await_resume if the coroutine was suspended in the co_await expression and later resumed ().

# Example:

```
#include <coroutine>
#include <iostream>
#include <stdexcept>
#include <thread>
```