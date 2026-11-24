```
```cpp
struct Resources {
    int fileDescriptor;
    std::string messageID;
    [[no_unique_address]] NotCopyable
    nc; // Ensure not copyable, but move works
};

int main() {
    Resources r1{3, "buffer"};
    //Resources r2{r1}; // Does not compile
}
```
```

For EBO, we must derive from the empty base class. In a lot of cases this makes no sense. In Listing 11.9 on page 295 Ressources could derive from NotCopyable instead of having a data member nc of type NotCopyable. In that case, EBO is possible. However, now we say that NotCopyable is a base of Ressources, which it isn't. We made the inheritance decision for efficiency reasons and not because there is an actual inheritance modeled. So we missed EBO, which we no longer have to do with [[no_unique_address]].

# 11.3 using enums

Class enums have been a valuable thing since C++11. As opposed to regular enums, their values are defined in the namespace of the enum. This helps us to keep our global namespace clean. One requirement that comes with class enums is that the enumerators need to be prefixed with the enum's name, which builds the namespace. This is the right thing in a lot of cases. However, imagine that you have to write a piece of code, where, in a narrow scope you need to access multiple if not all enumerators of such a class enum. Say you have a class enum Permission that contains the values