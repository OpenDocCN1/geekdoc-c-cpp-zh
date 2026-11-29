Encapsulate Global References

```
bool suspendedBuffer[BUFFER_SIZE];
};
Frame frameForAGG380;
void AGGController::suspend_frame()
{
  frame_copy(frame.suspendedbuffer,
             frame.activebuffer);
  clear(frame.activebuffer);
  flush_frame_buffer();
}
```

It might not seem like much of an improvement, but it is an extremely valuable first step. After we've moved the data to a class, we have separation and are poised to make the code much better over time. We might even want to have a FrameBuffer class at some point.

> When you use Encapsulate Global References, start with data or small methods. More substantial methods can be moved to the new class when more tests are in place.

In the previous example, I showed how to do Encapsulate Global References with global data. You can do the same thing with non-member functions in C++ programs. Often when you are working with some C API, you have calls to global functions scattered throughout an area of code that you want to work with. The only seam that you have is the linkage of calls to their respective functions. You can use Link Substitution (377) to get separation, but you can end up with better structured code if you use Encapsulate Global References to build another seam. Here is an example.

In a piece of code that we want to put under test, there are calls to two functions: GetOption(const string optionName) and setOption(string name, Option option). They are just free functions, functions not attached to any class, but they are used prolifically in code like this:

```
void ColumnModel::update()
{
  alignRows();
  Option resizeWidth = :GetOption("ResizeWidth");
  if (resizeWidth.isTrue()) {
    resize();
  } else {
    resizeToDefault();
  }
}
```

In a case such as this, we could look at some old standbys, techniques such as Parameterize Method (383) and Extract and Override Getter(352), but if the