```
~optional() = default;
```

There is more. This solution now is easily extendable by another destructor. By now, optional handles classes with Release but which are trivially wrong. Such a class results in calling the defaulted destructor, but then Release is never called. Think about the long requires-clause we would have to write with the type-trait version from the beginning. We would need to say that this fourth destructor is only for trivially destructible types that have a Release method. Certainly doable, but this approach starts blowing up. With the concept version we have so far, we can simply add a new destructor that has the HasRelease<T> constraint, and we are done.

```
  Only if not trivially destructible
~optional() requires NotTriviallyDestructible<T>;

  If not trivially destructible and has Release method
~optional() requires NotTriviallyDestructible<T> and
     HasRelease<T>;

  Trivial and has Release method
~optional() requires HasRelease<T>

{
     if(has_value) { value.as()->Release(); }
}

~optional() = default;
```

To summarize, prefer named concepts over ad hoc constraints or type-traits. This specifically is true for more complex concept-based overloading of methods if you want to benefit from concept subsumption.

# 1.13.1 Subsumption rule details

With the rules so far, we are good to go. Nevertheless, from time to time we need to know more details. Subsumption rules of concepts can get very complex. Before, we concluded to prefer named concepts over, well, everything else in a requires-clause. Now, let's dig into more details. Consider the AreSame concept we developed before