though IE9 does understand prefixed transforms, it doesn't understand transitions.
IE9 will get the transformed look, but will not animate it as it transitions to the
new value.

As new properties gain browser transition support, be careful what you include as
the value for the `transition-property`: it's possible that a property that doesn't
animate at the time you're writing your page eventually will, so be selective in the
properties you specify, and only use or default to all if you really want to animate
every property. If you want to transition more than one property, but not all, comma-
separate them:

```
.foo {
	transition-property: transform, color;
}
```

In itself, the `transition-property` property has no effect; that's because we still
need to specify the duration of the transition.

# The transition-duration Property

The `transition-duration` property sets how long the transition will take: the
duration of time it takes to go from the default state to the transitioned state. You
can specify this either in seconds (s) or milliseconds (ms). We'd like our animation
to be fairly quick, so we'll specify 0.2 seconds (0.2s), or 200 milliseconds (200ms):

```
transition-duration: 0.2s;
```

200ms is generally considered the optimum time for a transition: anything slower
will make the website seem slow, drawing generally unwanted attention to what
was supposed to be a subtle effect. Anything faster may be too subtle.

With those styles in place, our span will transition on hover. Notice that by default
the “reverse” transition also takes place over the same duration—the element returns
to its previous position.

# Automatic Graceful Degradation

While transitions are supported in all modern browsers, the fact that they're de-
clared separately from the properties that are changing means that those changes