++x ++x.val; return x.val
x++ x.val++; return previous x.val
--x
--x.val; return x.val
x-- x.val--; return previous x.val
x+=y x.val+=y; return x.val
x-=y x.val-=y; return x.val

To allow the C standard library to be compatible, the atomic member function types have freestanding equivalents:

# atomic_* operations (§iso.29.6.5) (continues)

All operations are noexcept

# atomic_is_lock_free(p)

Are objects of *p's type atomic?

# atomic_init(p,v)

Initialize *p with v

# Section 41.3.1

# atomic Types 1205

# atomic_* operations (continued) (§iso.29.6.5)

All operations are noexcept

# atomic_store(p,v)