```
x = Season(i);
return true;
}
return false;
}
```

This messages-based solution differs from the original solution (§39.3.2) in that the implementer of a set of Season strings for a new locale needs to be able to add them to a messages directory. This is easy for someone adding a new locale to an execution environment. However, since messages provides only a read-only interface, adding a new set of season names may be beyond the scope of an application programmer.

A _byname version (§39.4, §39.4.1) of messages is provided:

# 1154 Locales

# Chapter

39

```
template<class C>
class messages_byname : public messages<C> {
// ...
};
```

# 39.5 Convenience

# Interfaces

Beyond simply imbuing an iostream, the locale facilities can be complicated to use. Consequently, convenience interfaces are provided to