
```cpp
~shared_ptr() {
    if (!--puc) delete p;
}

private:
    T* p; // pointer to shared object
    atomic<int> puc; // pointer to use count
};
```

Here, `puc` is an atomic (allocated somewhere by a `shared_ptr` constructor), so that the decrement operation (`--`) is atomic and the new value is correctly reported in the thread destroying a `shared_ptr`.

The first argument of a compare-and-exchange operation (`expected` in the table) is a reference so that the object referred to can be updated if the operation fails to update its target (`desired` in the table). The difference between `compare_exchange_strong()` and `compare_exchange_weak()` is that the weak version can fail for “spurious reasons,” that is, some peculiarity of the hardware or other implementation of `x.compare_exchange_weak(expected,desired)` may cause a failure even if `x.val==expected`. Allowing such failures makes `compare_exchange_weak()` implementable on architectures where `compare_exchange_strong()` would be difficult or relatively expensive.

The classic compare-and-swap loop can be written like this:

```cpp
atomic<int> val = 0;
// ...
int expected = val.load(); // read current value
do {
    int next = fct(expected); // calculate new value
} while (!val.compare_exchange_weak(expected,next)); // write next to val or to expected
```

The atomic `val.compare_exchange_weak(expected,next)` reads the current value of `val` and compares it to `expected`; if equal, it writes `next` to `val`. If some other thread has written to `val` since we read it in preparation to an update, we have to try again. When we try again, we use the new value of `expected` obtained from `compare_exchange_weak()`. Eventually, the expected value will be written. The value of `expected` is “the current value of `val` as seen by this thread.” So, since `expected` is updated to the current value each time the `compare_exchange_weak()` is executed, we should never get an infinite loop.

Operations like `compare_exchange_strong()` are widely known as `compare-and-swap` operations (CAS operations). There is a potentially serious problem with all CAS operations (in any language and on any machine) known as the ABA problem. Consider adding a node at the head of a very simple lock-free singly-linked list if the `data` value is less than the head’s `data`:

```cpp
extern atomic<Link*> head; // the shared head of a linked list
Link* nh = new Link(data,nullptr); // make a link ready for insertion
Link* h = head.load(); // read the shared head of the list
do {
    if (h->data<data) break; // if so, insert elsewhere
    nh->next = h; // next element is the previous head
} while (!head.compare_exchange_weak(h,nh)); // write nh to head or to h
```

This is a simplified version of code that would insert **data** at the right position in an ordered linked list. I read the **head**, use it as the **next** of my new **Link**, and then write the pointer to my new **Link** to **head**. I do that repeatedly until no other thread has managed to change the **head** while I was getting **nh** ready.

Let us examine this code in some detail. Call the value of **head** that I read **A**. If no other thread changed the value of **head** before I executed my **`compare_exchange_weak()`**, it finds **A** in **head** and succeeds in replacing it with my **nh**. If some other thread changed the value of **head** to **B** and I read **A**, my **`compare_exchange_weak()`** will fail, and I’ll go around my loop to read **head** again.

This looks wrong. What could possibly go wrong? Well, after I read the value **A**, some other thread changed the value of **head** to **B** and recycled the **Link**. Then, some thread reused the node **A** and reinserted it at the **head** of the list. Now my **`compare_exchange_weak()`** finds **A** and does the update. However, the list had changed; the value of **head** went from **A** to **B** and then back to **A**. That change may be significant in many different ways, but in this simplified example, **A->data** may have changed so that the critical **data** comparison may be wrong. ABA problems can be very subtle and hard to detect. There are a variety of ways of dealing with the ABA problem [Dechev,2010]. I mention it here primarily to warn about the subtleties of lock-free programming. Integral **atomic** types offer **atomic** arithmetic and bit operations

| atomic<T> | for integral T (§iso.29.6.3) |
| :--- | :--- |
| x.val represents the value of the atomic x; all operations are noexcept | |
| `z=x.fetch_add(y)` | `x.val+=y; z is the previous x.val` |
| `z=x.fetch_add(y,order)` | `z=x.fetch_add(y); use order` |
| `z=x.fetch_sub(y)` | `x.val-=y; z is the previous x.val` |
| `z=x.fetch_sub(y,order)` | `z=x.fetch_sub(y); use order` |
| `z=x.fetch_and(y)` | `x.val&=y; z is the previous x.val` |
| `z=x.fetch_and(y,order)` | `z=x.fetch_and(y); use order` |
| `z=x.fetch_or(y)` | `x.val\|=y; z is the previous x.val` |
| `z=x.fetch_or(y,order)` | `z=x.fetch_or(y); use order` |
| `z=x.fetch_xor(y)` | `x.val^=y; z is the previous x.val` |
| `z=x.fetch_xor(y,order)` | `z=x.fetch_xor(y); use order` |
| `++x` | `++x.val; return x.val` |
| `x++` | `x.val++; return previous x.val` |
| `--x` | `x.val--; return previous x.val` |
| `x--` | `x.val--; return previous x.val` |
| `x+=y` | `x.val+=y; return x.val` |
| `x-=y` | `x.val-=y; return x.val` |
| `x&=y` | `x.val&=y; return x.val` |
| `x\|=y` | `x.val\|=y; return x.val` |
| `x^=y` | `x.val^=y; return x.val` |

Consider the popular **double-checked locking** idiom. The basic idea is that initializing some **x** must be done under a lock, you may not want to incur the cost of acquiring that lock every time you access **x** to see if the initialization has been done. Instead, you lock and initialize only if a variable **x_init** is **false**:

```cpp
X x;
mutex lx;                              // If we need a lock to initialize an X
atomic<bool> x_init {false};           // If the mutex to be used to lock x during initialization
                                       // an atomic used to minimize locking

void some_code()
{
    if (!x_init) {                     // Proceed if x is uninitialized
        lx.lock();
        if (!x_init) {                 // Proceed if x is still uninitialized
            // ... initialize x ...
            x_init = true;
        }
        lx.unlock();
    }
    // ... use x ...
}
```

Had `x_init` not been `atomic`, instruction reordering could have moved the initialization of `x` ahead of the apparently unrelated test of `x_init` (see §41.2.2). Making `x_init` atomic prevents that.

The `x_init` relies on the implicit conversion from an `atomic<T>` to a `T`.

This code can be simplified further by using RAII (§42.3.1.4).

The double-checked locking idiom is represented in the standard library by `once_flag` and `call_once()` (§42.3.3), so you don't have to write such code directly.

The standard library also supports atomic pointers:

**atomic<T> for Pointers (§iso.29.6.4)**

x.val represents the value of the atomic x; all operations are `noexcept`

| Operation | Effect |
|---|---|
| `z=x.fetch_add(y)` | `x.val+=y; z is the previous x.val` |
| `z=x.fetch_add(y,order)` | `z=x.fetch_add(y); use order` |
| `z=x.fetch_sub(y)` | `x.val-=y; z is the previous x.val` |
| `z=x.fetch_sub(y,order)` | `z=x.fetch_sub(y); use order` |
| `++x` | `++x.val; return x.val` |
| `x++` | `x.val++; return previous x.val` |
| `--x` | `--x.val; return x.val` |
| `x--` | `x.val--; return previous x.val` |
| `x+=y` | `x.val+=y; return x.val` |
| `x-=y` | `x.val-=y; return x.val` |

To allow the C standard library to be compatible, the atomic member function types have freestanding equivalents:

**atomic_* operations (§iso.29.6.5) (continues)**

All operations are `noexcept`

| Operation | Effect |
|---|---|
| `atomic_is_lock_free(p)` | Are objects of `*p`'s type atomic? |
| `atomic_init(p,v)` | Initialize `*p` with `v` |
| `atomic_store(p, v)` | Store **v** in `*p` |
| `x=atomic_load(p)` | Assign `*p` to **x** |
| `x=atomic_load(p)` | Load `*p` into **x** |
| `b=atomic_compare_exchange_weak(p,q,v)` | Compare and exchange `*p` and `*q`; **b**=`(*p==*q)` |
| ... about 70 more functions ... | |

## 41.3.2 Flags and Fences

In addition to the support for atomic types, the standard library offers two lower-level synchronization facilities: atomic flags and fences. The primary use of these is to implement the lowest-level atomic facilities, such as spinlocks and the atomic types. They are the only lock-free mechanisms that are guaranteed to be supported on every implementation (though all major platforms support atomic types).

Essentially no programmers need to use flags or fences. Those who do usually work closely with machine architects.

### 41.3.2.1 atomic Flags

An `atomic_flag` is the simplest atomic type and the only one with operations guaranteed to be atomic for every implementation. An `atomic_flag` represents a single bit of information. If necessary, the other atomic types can be implemented using `atomic_flag`.

The two possible values of an `atomic_flag` are called **set** and **clear**.

| Operation | Effect |
|---|---|
| `atomic_flag fi;` | The value of **fi** is undefined |
| `atomic_flag fi {};` | Default construct: the value of **fi** is **0** |
| `atomic_flag fi {ATOMIC_FLAG_INIT};` | Initialize **fi** to **clear** |
| `b=fi.test_and_set()` | Set **fi** and **b** is **fi**'s old value |
| `b=fi.test_and_set(order)` | Set **fi** and **b** is **fi**'s old value; use memory order **order** |
| `fi.clear()` | Clear **fi** |
| `fi.clear(order)` | Clear **fi**; use memory order **order** |
| `b=atomic_flag_test_and_set(flp)` | Set `*flp`; **b** is `*flp`'s old value |
| `b=atomic_flag_test_and_set_explicit(flp,order)` | Set `*flp`; **b** is `*flp`'s old value; use memory order **order** |
| `atomic_flag_clear(flp)` | Clear `*flp` |
| `atomic_flag_clear_explicit(flp,order)` | Clear `*flp`; use memory order **order** |

The **bool** return values are **true** for set and **false** for clear.
