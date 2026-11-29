numeric values gives:

# Dialekt, Dichtung, Di ät, dich, dichten

Writing a compare function that orders this sequence correctly according to the dictionary is an interesting exercise.

# 39.4.1.1 Named collate

A collate_byname is a version of collate for a locale named by a constructor string argument: template<class C>

```
class collate_byname : public collate<C> {
// note: no id and no new functions
public:
typedef basic_string<C> string_type;
explicit collate_byname(const char*, size_t r = 0); // construct from
named locale explicit collate_byname(const string&, size_t r = 0);
```

```
protected:
~collate_byname(); // note: protected destructor
int do_compare(const C* b, const C* e, const C* b2, const C* e2) const
override; string_type do_transform(const C* b, const C* e) const
override; long do_hash(const C* b, const C* e) const override;
};
```