
SomeFunc(smartPtr); // Ownership transferred to SomeFunc
// Don't use smartPtr in the caller any more!

This mechanism is obviously not intuitive to use. However, the advantage supplied by destructive copy smart pointers is that they ensure that at any point in time, only one active pointer points to an object. So, destructive copy is a good mechanism for returning pointers from functions, and you can use the “destructive” properties of smart pointers to your advantage.

The implementation of destructive copy pointers deviates from the implementation of other pointers, as shown in Listing 26.3.

> **Caution**
> std::auto_ptr is by far the most popular (or notorious, depending on how you look at it) pointer that follows the principles of destructive copy. Such a smart pointer is useless after it has been passed to a function or copied into another pointer.
> 
> std::auto_ptr was deprecated in C++11. Use std::unique_ptr instead.

## Input

## Listing 26.3 A Sample Destructive Copy Smart Pointer

```
template <typename T>
class destructivecopy_ptr
{
private:
    T* object;
public:
    destructivecopy_ptr(T* input) : object(input) {}
    ~destructivecopy_ptr() { delete object; }

    // copy constructor
    destructivecopy_ptr(destructivecopy_ptr& source)
    {
        // Take ownership on copy
        object = source.object;

        // destroy source
        source.object = 0;
    }

    // copy assignment operator
    destructivecopy_ptr& operator=(destructivecopy_ptr& source)
    {
        if (object != source.object)
        {
            delete object;
            object = source.object;
            source.object = 0;
        }
    }
};

int main()
{
    destructivecopy_ptr<int> num(new int);
    destructivecopy_ptr<int> copy = num;

    // num is now invalid
    return 0;
}
```

## Output

This code snippet produces no output

## Analysis

Listing 26.3 demonstrates the implementation of a destructive-copy smart pointer. Lines 10 through 17 and 20 through 28 contain the copy constructor and the copy assignment operator, respectively. These functions invalidate the source when making a copy; that is, the copy constructor sets the pointer contained by the source to NULL after copying it — hence the name destructive copy. The assignment operator does the same thing. Thus, num is actually invalidated in Line 34 when it is assigned to another pointer. This behavior is counterintuitive to the act of assignment.

## Caution

> The copy constructor and copy assignment operators that are critical to the implementation of destructive-copy smart pointers as shown in Listing 26.3 also attract a lot of criticism. Unlike most C++ classes, this smart pointer class cannot have the copy constructor and assignment operator accept const references, as it needs to invalidate the source after copying it. This is a deviation from traditional copy-constructor and assignment-operator semantics, and it also makes using the smart pointer class counterintuitive. Few programmers expect the copy source or the assignment source to be damaged after a copy or assignment step. The fact that such smart pointers destroy the source also makes them unsuitable for use in STL containers such as std::vector, or any other dynamic collection class that you might use. These containers need to copy your content internally and end up invalidating the pointers.

So, for more than one reason, you are advised to avoid using destructive-copy smart pointers in your programs.

> **Tip**
> 
> Use `std::unique_ptr` instead of the deprecated `std::auto_ptr`.
> However, note that `std::unique_ptr` cannot be passed by value due to its private copy constructor and copy assignment operator. It can only be passed as a reference argument.

## Using std::unique_ptr

`std::unique_ptr` was introduced in C++11, and is different from `auto_ptr` in the sense that it does not allow copy or assignment.

> **Tip**
> 
> To use the class `std::unique_ptr`, include this header:
> 
> `#include <memory>`

`unique_ptr` is a simple smart pointer similar to what's shown in Listing 26.1, but with an explicitly deleted (that is, disabled) copy constructor and assignment operator. Therefore, it's not possible to create a copy when passing as an argument to a function by value or via assignment. Listing 26.4 demonstrates the use of `unique_ptr`.

## Input

## Listing 26.4 Using std::unique_ptr

```
#include <iostream>
#include <memory> // include this to use std::unique_ptr
using namespace std;

class Fish
{
public:
    Fish() { cout << "Fish: Constructed!" << endl; }
    ~Fish() { cout << "Fish: Destructed!" << endl; }

    void Swim() const { cout << "Fish swims in water" << endl; }
};

void MakeFishSwim(const unique_ptr<Fish>& inFish)
{
    inFish->Swim();
}

int main()
{
    unique_ptr<Fish> smartFish(new Fish);

    smartFish->Swim();
    MakeFishSwim(smartFish); // OK, as MakeFishSwim accepts reference

    unique_ptr<Fish> copySmartFish;
    // copySmartFish = smartFish; // error: operator= is disabled

    return 0;
}
```

## Output

Fish: Constructed!
Fish swims in water
Fish swims in water
Fish: Destroyed!

## Analysis

Follow the construction and destruction sequence, which is visible in the output. Note that even though the object pointed to by `smartFish` was constructed in `main()`, as expected, it was destroyed (and automatically so) even without your having invoked the operator `delete`. This is the behavior of `unique_ptr`. The pointer that goes out of scope releases the object it owns via the destructor. Note in Line 23 how you can pass `smartFish` as an argument to `MakeFishSwim()`. This is not a copy step because `MakeFishSwim()` accepts the parameter by reference, as shown in Line 13. If you were to remove the reference symbol `&` from Line 13, you would immediately encounter a compile error caused by the private constructor. Similarly, assignment of one `unique_ptr` object to another, as shown in Line 26, is not permitted due to a private copy assignment operator.

In a nutshell, `unique_ptr` is safer to use than `auto_ptr` as it does not invalidate the source smart pointer object during a copy or an assignment. However, it allows simple memory management by releasing the object at the time of destruction.

## Tip

Listing 26.4 demonstrates that `unique_ptr` doesn't support copy:

```
copySmartFish = smartFish; // error: operator= is private
```

It does, however, support move semantics. Therefore, an option that would work is

```
unique_ptr<Fish> sameFish(std::move(smartFish));
// smartFish is empty henceforth
```

If you were to write a lambda expression that needed to capture `unique_ptr`, you would use the `std::move()` function (introduced in C++14) in your lambda capture:

```
std::unique_ptr<char> alphabet(new char);
*alphabet = 's';
auto lambda = [capture = std::move(alphabet)]() { std::cout <<
// alphabet is empty henceforth as contents have been 'moved'
lambda();
```

Don't be frustrated if the preceding code seems too exotic; it is complicated and covers a use case that most professional programmers would possibly never come across.

## Tip

When programming multithreaded applications, use `std::shared_ptr` together with `std::atomic<>` for thread-safe operations on shared data. C++20 introduces partial template specialization via `std::atomic<std::shared_ptr<T>>` for thread-safe object sharing using a smart pointer.

## Popular Smart Pointer Libraries

It's pretty apparent that the version of the smart pointer shipped with the C++ Standard Library is not going to meet every programmer's requirements. This is precisely why there are many smart pointer libraries out there.

Boost (www.boost.org) supplies some well-tested and well-documented smart pointer classes, among many other useful utility classes. You can find information on Boost smart pointers
