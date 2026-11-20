# PERFECT FORWARDING

Perfect forwarding is an important concept because it can significantly improve performance with large objects that take substantial time to copy or create. Perfect forwarding is only relevant in the context of a class or function template. At first sight it sounds a little complicated but once you grasp the idea, it is quite simple. So what is perfect forwarding?

Suppose you have a function, fun1(), that is parameterized by a class type, T. This could be a function template or be within a class template. Suppose also that fun1() is defined with an rvalue reference parameter of type T&&. You know from Chapter 6 that fun1() can be called with an argument that is an lvalue, an lvalue reference, or an rvalue. An lvalue or an lvalue reference argument results in the fun1() template instance having an lvalue reference parameter. Otherwise, it has an rvalue reference parameter.

Suppose further that fun1() calls another function, fun2(), that comes in two versions, one that has an lvalue reference parameter and the other with an rvalue reference parameter. fun1() passes the argument it receives as the argument to fun2(). Ideally, when the argument received by fun1() is an rvalue, you want it to call the version of fun2() that has an rvalue reference parameter so there is no moving or copying of the argument. When fun1() is called with an lvalue or an lvalue reference argument, you want it to call the version of fun2() that has an lvalue reference parameter. You want perfect forwarding of the argument to fun1(), in other words, so the code always maximizes efficiency.

To achieve this you need a way to convert the reference parameter in fun1() from an lvalue to an rvalue when the argument is an rvalue so you can pass it to fun2() as an rvalue. Then there will be no copying or moving of the argument. When the argument to fun1() is an lvalue or an lvalue reference, you want it left as it is in the call to fun2(). This is precisely what the std::forward() function template does. The template is defined in the <utility> header. If you pass an rvalue reference argument to std::forward(), it returns it as an rvalue. If you pass an lvalue reference to it, it returns it as an lvalue reference. Let's see it working.

# TRY IT OUT   Perfect Forwarding

This example uses the string class that I'll discuss in detail at the end of this chapter. In addition to showing perfect forwarding in action, the example demonstrates defining a template function as a member of a non-template class, and using a template with two type parameters. The example defines a Person class like this:

```
class Person
{
public:
// Constructor template
template<typename T1, typename T2>
Person(T1&& first, T2&& second) :
firstname {std::forward<T1>(first)}, secondname {std::forward<T2>(second)} {}

// Access the name
string getName() const
{

```