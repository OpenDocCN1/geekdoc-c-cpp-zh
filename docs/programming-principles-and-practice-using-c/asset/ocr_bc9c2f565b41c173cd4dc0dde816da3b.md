```
const T& operator[](int i) const { return *v[i]; }

int size() const { return v.size(); }

};
```

Vector_ref's destructor deletes every object passed to it as a pointer.

# E.5 An example: manipulating Widgets

Here is a complete program. It exercises many of the Widget/Window features. It is only minimally commented. Unfortunately, such insufficient commenting is not uncommon. It is an exercise to get this program to run and to explain it. Basically, when you run it, it appears to define four buttons:

```
#include "..//GUI.h"

using namespace Graph_lib;

class W7 : public Window {
    // four ways to make it appear that a button moves around:
    // show/hide, change location, create new one, and attach/detach
public:
    W7(int h, int w, const string& t);

    Button* p1;    // show/hide
    Button* p2;
    bool sh_left;

    Button* mvp;   // move
    bool mv_left;

    Button* cdp;   // create/destroy
    bool cd_left;

    Button* adp1;  // activate/deactivate
    Button* adp2;
    bool ad_left;

    void sh();     // actions
    void mv();
    void cd();
    void ad();
};
```