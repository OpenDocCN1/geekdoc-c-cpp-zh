```
// *******************************************************
// SPECIFICATION FILE for People Class
// *******************************************************

#include "Name.h"

class People
{
public:
    People();
    People(Name initName, char initRole);
    Name GetName() const;
    char GetRole() const;

private:
    Name name;
    char role;
};
```

The implementation of these functions is so straightforward that we can go directly to the code.

```
// *******************************************************
// IMPLEMENTATION FILE for People class
// *******************************************************

#include "People.h"

People::People()
{
    Name name(" * ", " * ", " * ");
    role = 'C';
}

// *******************************************************

People::People(Name initName, char initRole)
{
    name = initName;
    role = initRole;
}

// *******************************************************

Name People::GetName() const
{
    return name;
}

// *******************************************************

char People::GetRole() const
{
    return role;
}
```

# Aircraft Class