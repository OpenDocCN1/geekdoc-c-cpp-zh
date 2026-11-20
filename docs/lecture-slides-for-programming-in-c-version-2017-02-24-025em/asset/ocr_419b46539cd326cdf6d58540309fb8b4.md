```
class Abstract {
public:
    virtual ~Abstract() = 0; // pure virtual destructor
    // ... (no other virtual functions)
};

inline Abstract::~Abstract()
{ /* possibly empty */ }
```