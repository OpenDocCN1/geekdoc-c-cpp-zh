
## Supersede Instance Variable

C++ prevents this from happening. Other languages are more permissive. For instance, overridden methods can be called from constructors in Java, but I don't recommend doing it in production code.

In C++, this little protection mechanism prevents us from replacing behavior in constructors. Fortunately, we have a few ways to do this. If the object that you are replacing is not used in the constructor, you can use Extract and Override Getter (352) to break the dependency. If you do use the object but you need to make sure that you can replace it before another method is called, you can use Supersede Instance Variable. Here is an example:

```cpp
BlendingPen::BlendingPen()
{
    setName("BlendingPen");
    m_param = ParameterFactory::createParameter(
        "cn", "Fade", "Aspect Alter");
    m_param->addChild("Blend");
    m_param->addChild("add");
    m_param->addChild("Filter");
    setParamByName("cn", "blend");
}
```

In this case, a constructor is creating a parameter through a factory. We could use Introduce Static Setter (372) to get some control over the next object that the factory returns, but that is pretty invasive. If we don't mind adding an extra method to the class, we can supersede the parameter that we created in the constructor:

```cpp
void BlendingPen::supersedeParameter(Parameter *newParameter)
{
    delete m_param;
    m_param = newParameter;
}
```

In tests, we can create pens as we need them and call supersedeParameter when we need to put in a sensing object.

On the surface, Supersede Instance Variable looks like a poor way of getting a sensing object in place, but in C++, when Parameterize Constructor (379) is too awkward because of tangled logic in the constructor, Supersede Instance Variable (404) can be the best choice. In languages that allow virtual calls in constructors, Extract and Override Factory Method (350) is usually a better choice.

Generally, it is poor practice to provide setters that change the base objects that an object uses. Those setters allow clients to drastically change the behavior of an object during its lifetime. When someone can make those changes, you have to know the history of that object to understand what happens when you call one of its methods. When you don't have setters, code is easier to understand.

One nice thing about using the word supersede as the method prefix is that it is kind of fancy and uncommon. If you ever get concerned about whether people are using the superseding methods in production code, you can do a quick search to make sure they aren't.

### Steps

To Supersede Instance Variable, follow these steps:

- 1. Identify the instance variable that you want to supersede.
- 2. Create a method named supersedeXXX, where XXX is the name of the variable you want to supersede.
- 3. In the method, write whatever code you need to so that you destroy the previous instance of the variable and set it to the new value. If the variable is a reference, verify that there aren't any other references in the class to the object it points to. If there are, you might have additional work to do in the superseding method to make sure that replacing the object is safe and has the right effect.

## Template Redefinition

Many of the dependency-breaking techniques in this chapter rely on core object-oriented mechanisms such as interface and implementation inheritance. Some newer language features provide additional options. For instance, if a language supplies generics and a way of aliasing types, you can break dependencies using a technique called Template Redefinition. Here is an example in C++:

```cpp
// AsyncReceptionPort.h

class AsyncReceptionPort
{
private:
    CSocket m_socket;
    Packet *m_packet;
    int m_segmentSize;
    ...

public:
    AsyncReceptionPort();
    void Run();
    ...
};
```

```cpp
// AsyncReceptionPort.cpp

void AsyncReceptionPort::Run() {
    for(int n = 0; n < m_segmentSize; ++n) {
        int buffersize = m_bufferMax;
        if (n == m_segmentSize - 1)
            m_segmentSize = m_remainingSize;
        m_socket.receive(buffer, bufferSize);
        m_packet.mark();
        m_packet.append(receiveBuffer, bufferSize);
        m_packet.packet();
    }
    m_packet.finalize();
}
```

If we have code like this and we want to make changes to the logic in the method, we run up against the fact that we can't run the method in a test harness without sending something across a socket. In C++, we can avoid this entirely by making AsyncReceptionPort a template rather than a regular class. This is what the code looks like after the change. We'll get to the steps in a second.

```cpp
// AsyncReceptionPort.h

template<typename SOCKET> class AsyncReceptionPortImpl
{
private:
    SOCKET m_socket;
    Packet m_packet;
    int m_segmentSize;
    ...

public:
    AsyncReceptionPortImpl();
    void Run();
    ...
};

template<typename SOCKET>
void AsyncReceptionPortImpl<SOCKET>::Run()
{
    for(int n = 0; n < m_segmentSize; ++n) {
        int buffersSize = m_bufferSize;
        if (buffersSize == -1) {
            buffersSize = m_remainingSize;
        }
        m_socket.receive(m_receiveBuffer, bufferSize);
        m_packet.mark();
        m_packet.append(m_receiveBuffer,bufferSize);
        m_packet.append();
    }
    m_packet.finalize();
}

typedef AsyncReceptionPortImpl<CSocket> AsyncReceptionPort;
```

When we have this change in place, we can instantiate the template with a different type in the test file:

```cpp
// TestAsyncReceptionPort.cpp

#include "AsyncReceptionPort.h"

class FakeSocket
{
public:
    void receive(char *, int size) { ... }
};

TEST(Run,AsyncReceptionPort)
{
    AsyncReceptionPortImpl<FakeSocket> port;
    ...
}
```

The sweetest thing about this technique is the fact that we can use a typedef to avoid having to change references all through our code base. Without it, we would have to replace every reference to AsyncReceptionPort with AsyncReceptionPort<CSocket>. It would be a lot of tedious work, but it is easier than it sounds. We can Lean on the Compiler (315) to make sure that we've changed all the proper references. In languages that have generics but no type-aliasing mechanism such as typedef, you will have to Lean on the Compiler.

In C++, you can use this technique to provide alternate definitions of methods rather than data, but it is a little messy. The rules of C++ oblige you to have a template parameter, so you can pick a variable and make its type a template parameter at random—or introduce a new variable just to make the class parameterized on some type—but I would do that only as a last resort. I'd look very carefully to see if I could use the inheritance-based techniques first.

Template Redefinition in C++ has one primary disadvantage. Code that was in implementation files moves to headers when you templatize it. This can increase the dependencies in systems. Users of the template then are forced to recompile whenever the template code is changed.

In general, I bias toward using inheritance-based techniques for breaking dependencies in C++. However, Template Redefinition can be useful when the dependencies that you want to break are already in templatized code. Here is an example:

```cpp
template<typename ArcContact> class CollaborationManager
{
  ...
  ContactManager<ArcContact> m_contactManager;
  ...
};
```

If we want to break the dependency on m_contactManager, we can't easily use Extract Interface (362) on it because of the way that we are using templates here. We can, however, parameterize the template differently:

```cpp
template<typename ArcContactManager> class CollaborationManager
{
  ...
  ArcContactManager m_contactManager;
  ...
};
```

### Steps

Here is a description of how to do *Template Redefinition* in C++. The steps might be different in other languages that support generics, but this description gives a flavor of the technique:

- 1. Identify the features that you want to replace in the class you need to test.
- 2. Turn the class into a template, parameterizing it by the variables that you need to replace and copying the method bodies up into the header.
- 3. Give the template another name. One mechanical way of doing this is to suffix the original name with Impl.
- 4. Add a typedef statement after the template definition, defining the template with its original arguments using the original class name.
- 5. In the test file, include the template definition and instantiate the template on new types that will replace the ones you need to replace for test.
