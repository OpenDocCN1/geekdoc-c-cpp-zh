11.38 Think of an example of two classes where one class is a special case of the other, and write declarations for both classes, with the special case being written as a derived class.

11.39 What is the difference between private members and protected members?

11.40 What is the difference between member access specification and base class access specification?

11.41 Suppose a program has the following class declaration:

```
class CheckPoint
{
   private:
      int a;
   protected:
      int b;
      int c;
      void setA(int x) { a = x;}
   public:
      void setB(int y) { b = y;}
      void setC(int z) { c = z;}
};
```

Answer the following questions.

A) Suppose another class, Quiz, is derived from the CheckPoint class. Here is the first line of its declaration:

```
class Quiz : private CheckPoint
```

Indicate whether each member of the CheckPoint class is private, protected, public, or inaccessible:

+   - a
+   - b
+   - c
+   - setA
+   - setB
+   - setC

B) Suppose the Quiz class, derived from the CheckPoint class, is declared as

```
class Quiz : protected Checkpoint
```

Indicate whether each member of the CheckPoint class is private, protected, public, or inaccessible:

+   - a
+   - b
+   - c
+   - setA
+   - setB
+   - setC

C) Suppose the Quiz class, derived from the CheckPoint class, is declared as

```
class Quiz : public Checkpoint
```