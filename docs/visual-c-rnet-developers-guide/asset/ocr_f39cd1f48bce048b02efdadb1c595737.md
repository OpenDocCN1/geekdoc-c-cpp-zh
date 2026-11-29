```
MenuItem* FileItem = menu->MenuItems->Add("&File");
FileItem->MenuItems->Add("E&xit",
    new EventHandler(this, OnFileExit));

// Animate menu.
MenuItem* AnimateItem = menu->MenuItems->Add("&Animate");
AnimateItem->MenuItems->Add("&Start",
    new EventHandler(this,
    OnAnimateStart));
AnimateItem->MenuItems->Add("Sto&p",
    new EventHandler(this,
    OnAnimateStop));
Menu = menu;

// Initialize the bitmap.
oBitmap = new Bitmap("AnimatedTime.gif");
}

virtual ~Animated(void)
{
}

protected:
// Override OnPaint to allow graphics display.
void OnPaint(PaintEventArgs* e);

private:
// Declare all of the menu selections.
void OnFileExit(Object* sender, EventArgs* e);
void OnAnimateStart(Object* sender, EventArgs* e);
void OnAnimateStop(Object* sender, EventArgs* e);

// Declare an event handler for the animation.
void NextFrame(Object* sender, EventArgs* e);

// Declare local variables.
int    _DrawSelect;    // Drawing mode.
bool   _Animated;    // Animation active.
Bitmap* oBitmap;    // GIF bitmap.
};
```