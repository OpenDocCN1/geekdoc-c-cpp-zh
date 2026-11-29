```
template<typename T>
class Disk_ptr {
string identifier;
T* in_core_address;
// ...
public:
Disk_ptr(const string& s) : identifier{s}, in_core_address{nullptr} {{}
~Disk_ptr() { write_to_disk(in_core_address,identifier); }
T* operator->()
{
if (in_core_address == nullptr)
in_core_address = read_from_disk(identifier);
return in_core_address;
}
};
};
Disk_ptr might be used like this:
struct Rec {
string name;
// ...
};
```