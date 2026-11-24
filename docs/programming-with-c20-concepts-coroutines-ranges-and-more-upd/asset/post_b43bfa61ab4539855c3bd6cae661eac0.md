
![](img/635f34fb26e1a64d26e9e1f28a5b522d_74_0.png)

Figure 2.2: How the different coroutine elements interact with each other.

```cpp
iterator() = default;
iterator(std::coroutine_handle<PT> hco)
    : mCoroHdl(hco)
{
    resume();
}

void operator++() { resume(); }
bool operator==(const iterator&) const
{
    return mCoroHdl.done();
}

const auto& operator*() const
{
    return mCoroHdl.promise().mValue;
}
} // namespace coro_iterator
```

As you can see, the implementation of iterator is nothing special. This implementation is not different from any other iterator. One thing to point out here is that iterator does not call destroy on the coroutine handle. The reason is that generator controls the lifetime of the coroutine-handle. iterator is only allowed to have a temporary view of the data.

## 2.3.6 Coroutine customization points

Figure 2.3 on page 76 shows the flow of a coroutine and the customization points. We have already seen and used most of them in our example counter. There are probably two important additional customization points. We start with get_return_object_on_allocation_failure. The existence of this static method controls which operator new is called. For a PromiseType with that function, the operator new(size_t, nothrow_t) overload gets called. Should operator new return a nullptr, then get_return_object_on_allocation_failure is invoked to obtain some kind of backup object. This prevents the program from crashing due to a nullptr access. However, the coroutine will, of course, not run. Instead, such a coroutine looks like it has already finished. Without get_return_object_on_allocation_failure and a nullptr returned from the new-call, we end up with a nullptr access, which we can catch as an exception. With that, we can control the behavior of a failed allocation.

The second customization point we haven't discussed yet is unhandled_exception. We will do so in §2.9 on page 102.

As we have a lot of implementation freedom with all the customization points, Table 2.2 on page 77 summarizes all customization points and their return types.

Figure 2.3: The coroutine state machine and the PromiseType customization points.

Start coroutine creation
Allocate coroutine frame
on failure
PromiseType::get_return_object_on_allocation_failure()
Finished
Copy coroutine promises into coroutine frame
Call PromiseType constructor
p.get_return_object()
p.initial_suspend()
suspend_always
wait for resume()
suspend_never
co_await / co_return
on exception
promise.unhandled_exception()
on return
co_yield
on co_yield
on co_return / implicit return
p.final_suspend

Table 2.2: Coroutine customization points

| Name | Required | Type | Returns |
| :--- | :--- | :--- | :--- |
| get_return_object_on_allocation_failure() | | Ps | Generator |
| get_return_object() | y | P | Generator |
| initial_suspend() | y | P | std::suspend_always / std::suspend_never |
| final_suspend() noexcept | y | P | std::suspend_always / std::suspend_never |
| unhandled_exception() | y | P | void |
| return_void() / return_value(T) | y | P | void |
| yield_value(T) | y b | P | std::suspend_always / std::suspend_never |
| await_transform(T) | | P | Awaiter |
| T::operator co_await() | | Co | Awaiter |
| operator co_await(T) | | Go | Awaiter |
| operator new(size_t) | | Pg | void* |
| operator new(size_t, std::nothrow) | | Pg b | void* |
| template<typename... Ts> operator new(size_t, Ts...) | | P | void* |
| operator delete(void*, size_t) | | Pg | void |
| await_ready() | y | A | bool |
| await_suspend(std::coroutine_handle<>) | y | A | bool / void |
| await_resume() c | y | A | T / void / std::coroutine_handle |

P = Promise
Ps = static in Promise
Pg = Promise or global
A = Awaitable
Go = Global operator for T
Co = Class operator for T

a For co_yield.
b Used when get_return_object_on_allocation_failure() is present.
c Marking it as noexcept changes code generation.

## 2.3.7 Coroutines restrictions

There are some limitations in which functions can be a coroutine and what they have to look like.

- constexpr-functions cannot be coroutines. Subsequently, this is true for consteval-functions, which we will also see later.
- Neither a constructor nor a destructor can be a coroutine.
- A function using varargs. A variadic function template works.
- A function with plain auto as return-type, or with a concept type, cannot be a coroutine. auto with trailing return-type works.
- Further, a coroutine cannot use plain return, it must be either co_return or co_yield.
- And last but not least, main cannot be a coroutine.

Lambdas, on the other hand, can be coroutines.

## 2.4 Writing a byte-stream parser the old way

Now that we have seen the elements of a coroutine let's apply them to an example. We will see how coroutines can improve our code, using as an example, the implementation of a parser.

Suppose we want to parse a data-stream containing the string “Hello World” for this example.

In the past, I often have written a data-stream parser. The task is to parse a stream of arbitrary data divided into frames. The trick is to detect the start and end of a frame. Most of the time, I used some variation of what Tanenbaum describes in his book Computer Networks [3] to implement the parser and the protocol.

Now, what do we have there? A protocol that contains a special ESC byte (not to be confused with American Standard Code for Information Interchange (ASCII) ESC, 0x1B), which stands for escape. ESC’s job is to escape all other protocol bytes. In the payload, each byte with the same value as ESC is also escaped with ESC. That way, the protocol can contain the full width of a byte and not only printable characters. With this marker, we can search in a byte-stream for the beginning of a frame. A frame starts with ESC + SOF, where SOF stands for Start Of Frame. Figure 2.4 shows the state chart and control flow of a parser for this protocol.

![](img/635f34fb26e1a64d26e9e1f28a5b522d_79_0.png)

Figure 2.4: State machine diagram of the byte-stream parser protocol.

![](img/635f34fb26e1a64d26e9e1f28a5b522d_79_1.png)

Figure 2.5: Input stream for the parser.

The two protocol flags are encoded as follows:

```cpp
static const byte ESC{ 'H' };
static const byte SOF{0x10};
```

Using 'H' as ESC was a deliberate choice. That way, we must escape ASCII data when we assume that we use our parser with the input stream as shown in Figure 2.5. This is the case for the string Hello World we like to process.

How can we implement this protocol? There are various ways. Most likely, we tend to create a class to track the state. Literature also tells us about various patterns we can apply, such as the state pattern. Below, I show the likely more unusual approach, an implementation in a single function using static variables.

```cpp
template<typename T>
void ProcessNextByte(byte b, T&& frameCompleted)
{
    static std::string frame{};
    static bool   inHeader{false};
    static bool   wasESC(false);
    static bool   lookingForSOF{false};

    if(inHeader) {
        if((ESC == b) && !wasESC) {
            wasESC = true;
            return;
        } else if(wasESC) {
            wasESC = false;
            if((SOF == b) || (ESC != b)) {
                // if b is not SOF discard the frame
                if(SOF == b) { frameCompleted(frame); }

                frame.clear();
                inHeader = false;
                return;
            }
        }

        frame += static_cast<char>(b);
    } else if((ESC == b) && !lookingForSOF) {
        lookingForSOF = true;
    } else if((SOF == b) && lookingForSOF) {
        inHeader = true;
        lookingForSOF = false;
    } else {
        lookingForSOF = false;
    }
}
```

One view on this implementation is that the code is somewhat ugly. I’m not really using C++ here. It is more like C. No classes and no static variables. We cannot have two Parse routines working simultaneously. In fact, we even have no way to reset Parse once the function was called the first time. That all yells, class! I know. But if you look at Parse, you can see that everything is there. Whether the states are really traceable in a class design is not always the case. I chose this implementation on purpose, not because of the ugliness but because this implementation is and should be all we need. However, with normal functions, this is what we end up with. Then came Object Oriented Programming (OOP), and we started using classes in C++. That was many years ago. Now we have C++20 and coroutines. Let’s see how this code looks if we transform it into coroutines in the next section.

## 2.5 A byte-stream parser with Coroutines

The task is to improve the parser from the former section by using coroutines. We already have seen some of the pieces we need to refactor the byte-stream parser from regular functions into coroutines. This time, let’s start by looking at how we can implement the Parse function using coroutines. Once this is done, we develop the relevant pieces to make Parse work.

### 2.5.1 Writing the Parse function as coroutine

The heart of this whole byte-stream parser is the Parse function. Of course, Parse is a coroutine. Parse returns the type FSM, a different kind of generator. At this point, we can see the power coroutines give us. But see for yourself before I walk you through the code. Here is the implementation of Parse:

```cpp
FSM Parse()
{
while(true) {
byte b = co_await byte();
```
