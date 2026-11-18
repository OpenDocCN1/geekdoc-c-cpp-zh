```
data = NULL;
})
// Copy constructor
v_string(const v_string &old)
{
if (data != NULL)
{
delete[] data;
data = NULL;
}
data = strdup(old.data);
})
// operator =
v_string & operator = (
const v_string &old)
{
if (this == &old)
return (*this);

if (data != NULL)
{
delete[] data;
data = NULL;
}
if (old.data == NULL)
{
data = NULL;
return (*this);
}

data = strdup(old.data);
return (*this);
})
public:
// Set a value
void set(
// New string value
const char *const new_data
)
{
if (data != NULL)
{
delete [] data;
data = NULL;
}
data = strdup(new_data);

})
```