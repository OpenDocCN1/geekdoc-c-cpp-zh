# Transfer of Ownership by unique_ptr

A unique_ptr provides the semantics of exclusive ownership. However, it's up to the programmer to ensure that no two unique pointers are initialized by the same pointer:

```
std::string* sp = new std::string("hello");
std::unique_ptr<std::string> up1(sp);
std::unique_ptr<std::string> up2(sp); // ERROR: up1 and up2 own same data
```

Unfortunately, this is a runtime error, so the programmer has to avoid such a mistake.

This leads to the question of how the copy constructor and the assignment operator of unique_ptr operate. The answer is simple: You can't copy or assign a unique pointer if you use the ordinary copy semantics. However, you can use the move semantics provided since C++11 (see Section 3.1.5, page 19). In that case, the constructor or assignment operator transfers the ownership to another unique pointer.14

Consider, for example, the following use of the copy constructor:

```
// initialize a unique_ptr with a new object
std::unique_ptr<ClassA> up1(new ClassA);
```

```
// copy the unique_ptr
std::unique_ptr<ClassA> up2(up1); // ERROR: not possible
```

```
// transfer ownership of the unique_ptr
std::unique_ptr<ClassA> up3(std::move(up1)); // OK
```

After the first statement, up1 owns the object that was created with the new operator. The second, which tries to call the copy constructor, is a compile-time error because up2 can't be another owner of that object. Only one owner at a time is allowed. However, with the third statement, we transfer ownership from up1 to up3. So afterward, up3 owns the object created with new, and up1 no longer owns the object. The object created by ClassA gets deleted exactly once: when up3 gets destroyed.

The assignment operator behaves similarly:

```
// initialize a unique_ptr with a new object
std::unique_ptr<ClassA> up1(new ClassA);
std::unique_ptr<ClassA> up2; // create another unique_ptr
```

```
up2 = up1; // ERROR: not possible
up2 = std::move(up1); // assign the unique_ptr
// transfers ownership from up1 to up2
```

Here, the move assignment transfers ownership from up1 to up2. As a result, up2 owns the object previously owned by up1.

14 Here is the major difference with auto_ptr, which did transfer the ownership with the ordinary copy semantics, resulting in a source of trouble and confusion.