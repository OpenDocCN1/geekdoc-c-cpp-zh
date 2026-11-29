n=wp.use_count() n is the number of shared_ptrs to *cp; noexcept
wp.expired()

Are there any shared_ptrs to *cp? noexcept

sp=wp.lock()

Make a new shared_ptr for *cp; noexcept

x=wp.owner_before(pp) x is an ordering function (strict weak order;
§31.2.2.1); pp is a shared_ptr or a weak_ptr

swap(wp,wp2) wp.swap(wp2); noexcept

Consider an implementation of the old “asteroid game.” All asteroids are
owned by “the game,”

but each asteroid must keep track of neighboring asteroids and handle
collisions. A collision typically leads to the destruction of one or more
asteroids. Each asteroid must keep a list of other asteroids in its
neighborhood. Note that being on such a neighbor list should not keep an
asteroid

“alive” (so a shared_ptr would be inappropriate). On the other hand, an
asteroid must not be

# Section 34.3.3

# weak_ptr

995

destroyed while another asteroid is looking at it (e.g., to calculate the effect
of a collision). And obviously, an asteroid destructor must be called to
release resources (such as a connection to the graphics system). What we
need is a list of asteroids that might still be intact and a way of “grab-bing
onto one” for a while. A weak_ptr does just that:

void owner()