Here's a modified version of StringValue that includes a shareability flag:

```
class String {
private:
struct StringValue {
size_t refCount;
bool shareable; // add this line
char *data;
StringValue(const char *initValue);
~StringValue();
};
...
String::StringValue::StringValue(const char *initValue)
: refCount(1) // add this comma
shareable(true) // add this line
{
data = new char[strlen(initValue) + 1];
strcpy(data, initValue);
}
String::~StringValue()
delete [] data;
}
```

As you can see, not much needs to change; the three lines that require modification are flagged with comments. Of course, String's member functions must be updated to take the shareable field into account. Here's how the copy constructor would do that:

```
String::String(const String& rhs)
{
if (rhs.value->shareable) {
value = rhs.value;
++value->refCount;
}
else {
value = new StringValue(rhs.value->data);
}
}
```

All the other String member functions would have to check the shareable field in an analogous fashion. The non-const version of operator[] would be the only function to set the shareable flag to false: