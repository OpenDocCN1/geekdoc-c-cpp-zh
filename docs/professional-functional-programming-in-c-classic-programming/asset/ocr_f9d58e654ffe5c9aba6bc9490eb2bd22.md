The main issue with this class, apart from infinite looping, is that it returns itself as the IEnumerator implementation every time. An enumerator is expected to have an idea of a position within the collection, that is, the value that is returned by Current when it's called. Assuming that multiple iteration processes are active at the same time, it must be possible to distinguish the positions that these processes are currently at. You don't have to think multiple threads for this; it would be enough that one iteration is started and iterated for a bit, then another one is started, and so on — an implementation like the preceding one breaks as soon as a second iteration is required.

The following implementation of an EndlessList class uses separate classes for IEnumerator and IEnumerable. The classes are nested, although they don't need to be. But in reality, nesting the enumerator implementation within the enumerable is a common pattern. To make things a bit more practical, this implementation also uses integer values instead of returning the same string all the time.

There's still one major difference compared to most real-world implementations: there's no data encapsulated in the outer list implementation. You may wonder why this example wasn't constructed in a more realistic fashion. The answer is that it would have meant either creating some rather complex data structure code, or using an existing data structure, which would have made the example unrealistic in a different way because all the standard data structures already have their own IEnumerable implementation.

```
public class EndlessList : IEnumerable {
    public class Enumerator : IEnumerator {
        int val = -1;

        public object Current {
            get { return val; }
        }

        public bool MoveNext() {
            val++;
            return true;
        }

        public void Reset() {
            val = -1;
        }
    }

    public IEnumerator GetEnumerator() {
        return new Enumerator();
    }
}
```

This pattern of implementing value sequences is very flexible and quite powerful. In certain circumstances, however, it can be quite hard to implement—for instance, if the data in the list doesn't easily allow sequential and/or random access. Most importantly, though, creating such implementations isn't quick and easy. Sometimes algorithmic problems have easy solutions based on sequences, but on the basis of explicit interface implementation, .NET iterators don't lend themselves well to the creation of ad hoc iterators to solve such problems.