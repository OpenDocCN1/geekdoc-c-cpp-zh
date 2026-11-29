```
// ...

};

class LS_maker : public Ival_maker {
// make LS versions

public:
ptg10564057

Ival_dial* dial(int, int) override;

Popup_ival_slider* popup_slider(int, int) override;

// ...

};
```

Each function creates an object of the desired interface and implementation type. For example: Ival_dial* BB_maker::dial(int a, int b)

```
{
return new BB_ival_dial(a,b);
}
```

```
Ival_dial* LS_maker::dial(int a, int b)

{
return new LS_ival_dial(a,b);
}
```

Given an Ival_maker, a user can now create objects without having to know exactly which user-interface system is used. For example: