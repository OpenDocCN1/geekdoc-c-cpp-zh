
developer to have unneeded string concatenations. Java standard logging, does not have this problem but has method arguments that are more awkward to use (in the author's opinion). This tends to cause developer to not use it. With built-in logging, the equivalent code would look like the following:

```
for (i = 0; i<10000; i++){
    cum += i;
    log.log(Level.FINE, "Iteration {} cumulative = {}",
    new Object[]{i,cum});
}
```

This avoids the string concatenation but requires creation of an array of objects, which still leads to inefficiency. The time to execute the above loop with logging disabled was 2.5 ms.

SLF4J has the added advantage that it is a thin layer on top of either Log4j, Java logging, or Commons logging. The developer has the advantage of coding using a convenient API with good performance while “hedging their bet” on the underlying logging infrastructure.

## 7.5 Minimize Iterator Creation to Reduce Jitter and Garbage Collector Activity

The java.util.Iterator interface is widely used in Java’s collection classes. However, creating an iterator requires object instantiation and future garbage collection. Though the developer cannot change the design of the standard Java libraries the developer may be able to reduce iterator creation for their own collection classes if:

- Only a single thread will iterate over the collection.
- The collection contents do not change over the course of the iteration.

If these conditions are met, then there are various ways to reduce iterator instantiation. One way is to have the collection class instantiate an iterator only if the contents have changed. The iterator implementation can have a way to reset the iterator before the next use. This reduces the number of iterators that are created if the collection changes slowly.

If there are multiple threads accessing a collection, it is possible to create an iterator-per-thread using the java.lang.ThreadLocal facility.

Finally, there is at least one library developed to minimize iterator instantiation; Javolution[72]. Developers concerned with jitter should look to see if Javolution’s collection classes are suitable.

## 7.6 Consider Alternative Collection Classes

The standard collection classes are based on objects. Maps and sorted lists require comparators that handle the appropriate object types. When the keys or list contents are primitive types, the collections can be specialized for faster insertion, search, and removal. There are alternative collection classes that have been developed. The reader should be aware of Fastutil[7], Apache commons primitives[4], Guava[5], Trove[6], and Apache commons collections[7]. There are others.

## 7.7 Inheritance and Use of the Final Keyword

Invoking subclass methods in Java is efficient. It might seem that the deeper the inheritance chain is the less efficient method invocation would be. This is not the case. Java method lookup involves a single indexed lookup in an internal table.

Method lookup and invocation time is constant relative to the inheritance depth.

We expected and confirmed that using the “final” keyword would provide a hint to the Runtime that calls to a final method could be optimized. A test was devised to measure the time to call methods of a parent class with various children. The class is shown in Listing 7-1.

### Listing 7-1. Parent Class

```
public class Parent {
    static int sa;
    static final public int m4() { return sa; }
    static final public int m5(Parent p) { return p.a; }

    int a;
    public int m1() { return a; }
    public int m2() { return a; }
    final public int m3() { return a; }
}
```

In the class, m1() is not final; m3() is final. The test code instantiates subclasses but invokes methods via references typed as Parent—such that the Runtime cannot tell that the non-final class has not been overridden. After suitable warming, 100,000,000 invocations of m1() took 314 ms. The same number of invocations of m3() required 100 ms—three times as fast. In highly recursive algorithms with small method bodies, method call times can be a significant part of total runtime. From the experiment, one can generalize the following:

Mark methods in parent classes that will never be overwritten using the “final” keyword.

The time to invoke the final static method m4() 100,000,000 times was very fast—5.3 ms. The JVM probably in-lined the method.

Class methods that don’t require access to instance fields should be marked “static” for potential speed savings.

- [7] See fastutil, <http://fastutil.dsi.unimi.it/>
- [4] See Apache commons primitives, <http://commons.apache.org/primitives/>
- [5] See Guava, <https://code.google.com/p/guava-libraries/>
- [6] See Trove, <http://trove.starlight-systems.com/>
- [7] See Apache commons collections, <http://commons.apache.org/collections/>

## 7.8 Avoid Allocating Java-Side Data If It Is Repeatedly Passed to Native Libraries

Converting Java data so it is natively accessible by C libraries takes time. If there is a sequence of native processing operations it is better to use BridJ or SWIG to allocate buffer space natively to avoid this conversion time. Of course, there are many considerations here such as which data should be allocated natively, which should be allocated in Java, which should be duplicate, when to copy it back and forth, etc. But these are application-specific considerations that have to be addressed specifically.

## 7.9 Use Lazy Instantiation and Deferred Initialization If Application Startup Needs Expediting

Application initialization will generally be longer for Java than for C as discussed in a previous section. Different vendors have different ways to expedite loading including class ahead-of-time (AOT) compilation and caching. The developer can code classes to do minimal state initialization at class loading and instantiation. These can be deferred until the first time a class is used, though that then adds to the time for the first execution. Even the instantiation of singleton classes might be deferred until first needed.

## 7.10 Cache Read-Only References to Instance and Class Fields

When accessing read-only class and instance fields from a method, it is generally faster to retrieve them once within the method then use the local method variable throughout the rest of the method. This also applies within inner classes where access to a final variable is really access to an anonymous classes instance variable.

## 7.11 Alternatives to Conditional Compilation

A standard though underutilized Java feature is the use of assertions. In Java, an assertion is a Boolean expression that is expected to return true. The expression can even be a function invocation that returns a Boolean result. Java assertions are disabled by default. If they are disabled, the condition of the assertion is never actually evaluated. When disabled, assertions have a very small run time impact.

In C, one might accomplish selective use of development-time assertions using C macros. But that requires recompilation for deployment to remove them from the executable code. Using Java assertions for development can help detect problems sooner in development and contribute to development productivity.

> Use Java assertions for development with little performance impact in deployment.

Another helpful mechanism is the use of `static final` Boolean variables (set to false) to bracket out code that might be used for development-only. The compiler will not generate code if the variable is used as the condition in an if-then statement.

> Use “static final boolean” variables to conditionally compile/elide development-only code.

## 7.12 “Warm” Key Code Paths

Applications running on JVMs that use JIT compiler optimizations will typically get faster after a while. A satisfactory number of iterations depends on the code details especially when nested loops and multiple levels of method calls are involved. The best thing is to structure the application to allow separate warming of key code paths, then time the warming after a certain number of iterations.

This works well for “server” style applications that start and then wait for an external event to trigger processing or a response. This is also appropriate for applications that need to achieve a certain throughput before the application is fully “up.”

## 7.13 Share the Central Processing Unit Cores

One lesson learned the hard way by this investigator was the unpredictability of a fully loaded processor. If an application is running multiple compute-bound threads, it is easy to demand too much of the available cores. In some of the initial tests on parallelism, a four-way load split performed more poorly than a three-way load split even when not running at real-time priority. Most likely not only was the operating system starved, but also the garbage collector was starved.

There are two approaches that can be taken. One is to reserve one core for operating system use. The other is to intentionally add monitoring code to compute heavy tasks such that if computations have been going for too long the code will intentionally yield time to other threads.

Reserving an entire core for the operating system does not completely solve the problem because it leaves the garbage collector competing with compute threads on the remaining cores. Furthermore, the operating system most likely will not need all the horsepower of an entire core. This means that compute bound threads may have no choice but to implement the second option.

Of course, usually there is some form of I/O involved, and compute-bound tasks are usually broken up by I/O. But it is worth keeping this issue in mind because unless the application is instrumented to measure execution times and unless comparisons are performed under different load-splitting alternatives, the developer may not realize that performance is worse than it should be.
