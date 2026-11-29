Several alternative approaches can be taken to achieve this. Here, I present one that maps cleanly into the C++ language.

First, I specify class `ival_box` as a pure interface:

```
class ival_box {
    public:
        virtual int get_value() = 0;
        virtual void set_value(int i) = 0;
        virtual void reset_value(int i) = 0;
        virtual void prompt() = 0;
        virtual bool was_changed() const = 0;
        virtual \"ival_box() { }
};
```

This is much cleaner than the original declaration of ival_box. The data is gone and so are the simplistic implementations of the member functions. Gone, too, is the constructor, since there is no data for it to initialize. Instead, I added a virtual destructor to ensure proper cleanup of the data that will be defined in the derived classes.

The definition of `ival_slider` might look like this:

```
class ival_slider : public ival_box, protected BBwidget {
    public:
        ival_slider(int,int);
        ~ival_slider() override;

        int get_value() override;
        void set_value(int i) override;
        // ...

    protected:
        // ... functions overriding BBwidget virtual functions
        // (e.g., BBwidget::draw(), BBwidget::mouseHit()) ...

    private:
        // ... data needed for slider ...
};
```

The derived class `ival_slider` inherits from an abstract class (`ival_box`) that requires it to implement the base class’s pure virtual functions. It also inherits from `BBwidget` which provides it with the means of doing so. Since `ival_box` provides the interface for the derived class, it is derived using `public`. Since `BBwidget` is only an implementation aid, it is derived using `protected` (§20.5.2). This implies that a programmer using `ival_slider` cannot directly use facilities defined by `BBwidget`. The interface provided by `ival_slider` is the one inherited from `ival_box`, plus what `ival_slider` explicitly declares. I used `protected` derivation instead of the more restrictive (and usually safer) `private` derivation to make `BBwidget` available to classes derived from `ival_slider`. I used explicit `override` because this “widget hierarchy” is exactly the kind of large, complicated hierarchy where being explicit can help minimize confusion.

Deriving directly from more than one class is usually called *multiple inheritance* (§21.3). Note that `ival_slider` must override functions from both `ival_box` and `BBwidget`. Therefore, it must be derived directly or indirectly from both. As shown in §21.2.1.1, deriving `ival_slider` indirectly from `BBwidget` by making `BBwidget` a base of `ival_box` is possible, but doing so has undesirable side