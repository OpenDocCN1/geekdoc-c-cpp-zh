In the template head of the class template custom_take_view, we directly start applying concepts 1. This class should work only with a view type. This concept checks that R is a range that is movable, default initializable, and is a view. The last concept checks whether R is derived from view_base. Our custom_take_view derives from view_base with the help of view_interface, using Curiously Recurring Template Pattern (CRTP).

After the head, we declare the required data members 2. In 3 we ensure that custom_take_view is default-constructible. The next constructor in 4 is used when our view is created from a range and a count. This is the second item in the list in §3.6 on page 118.

The view_interface requires a couple of members, which are implemented in 5. The actual implementation for begin and end is presented in 6. Here we use the ranges begin version. In end you can see the actual implementation, the only part here that does something other than setting defaults. Using std::ranges::next, we retrieve the next iterator element after begin with an offset of count. With that, we already have a working implementation of custom_take_view.

Please note that this is a simplified version. The STL has to deal with different range types, depending on whether R is a simple_view or a sized_range. We leave this out here.

What is also needed is the Class Template Argument Deduction (CTAD) deduction guide in 6. Without this deduction guide, we cannot create a custom_take_view just by passing a range and a count.

We now have the base for our custom_take_view. Let's make our view fit nicely into all the other ranges and add the missing range adaptor.

# 3.10.2 A range adaptor for custom_take_view

The next thing we need for custom_take_view is a range adaptor. Let's add this. The code you see below should in practice be wrapped in a dedicated namespace like details. This is left out here.

```
```cpp
template <std::integral T>  // Only integrals
struct custom_take_range_adaptor_closure {
    T count_;               // Store the count
    constexpr custom_take_range_adaptor_closure(T count)
```
```