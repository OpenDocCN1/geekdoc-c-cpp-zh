```
// display image
};
```

```
struct CCowboy : Cowboy{
using Cowboy::Cowboy;
// inherit construtors
virtual void cow_draw() = 0;
// force derived class to overrid ide
void draw() override final { cow_draw(); }

// pull gun from holster
};
```

```
class Cowboy_window : public CCowboy, public WWindow {
public:

void cow_draw() override;

void win_draw() override;

// ...

};
```

Or graphically:

+   Window
+   Cowboy
+   WWindow