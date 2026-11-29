```
// ...
};
```

or graphically:

+   - SimObj
+   - Widg et
+   - Satellite
+   - Displayed
+   - Comm_sat
+   - Telstar

Interestingly enough, this is exactly the technique we would use to disambiguate in the unlikely case where two base classes provided operations with exactly the same name, but with different semantics: add an interface layer. Consider the classical (but mostly hypothetical/theoretical) example of a class of a draw() member function in a video game involving cowboys: class Window {

```
ptg10564057

public:

void draw();

// display image

// ...
};

class Cowboy {
```