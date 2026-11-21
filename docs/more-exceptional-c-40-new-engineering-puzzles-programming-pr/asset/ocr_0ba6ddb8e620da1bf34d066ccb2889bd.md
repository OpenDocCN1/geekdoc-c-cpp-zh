returned by operator[]() into the string must be considered invalid after the next mutating operation. That is, code like this:

```
// Example 15-3: Why references are
// invalidated by mutating operations
//
void f( Optimized::String& s )
{
    char& rc = s[0];
    s.Append( 'i' );
    rc = 'x';    // error: oops, buffer may have
                 // moved if s did a reallocation
}
```

should already be documented as invalid, whether or not the string uses copy-on-write. In short, calling a mutator clearly invalidates references into the string because you never know if the underlying memory may move—and move invisibly, from the point of view of the calling code.

Given that fact, in Example 15-2, rc would be invalidated anyway by the next mutating operation on s. So instead of marking s as "unshenable for all time" just because someone might have remembered a reference into it, we could just mark it "unshenable until after the next mutating operation," when any such remembered reference would be invalidated anyway. To the user, the documented behavior is the same.

# Do any of the other members need to be changed because of the new member functions? Explain.

As we can now see, the answer is yes.

First, we need to be able to remember whether a given string is currently unshenable so that we won't use reference counting when copying it. We could just throw in a Boolean flag. To avoid even that overhead, though, let's just encode the "unshenable" state directly in the refs count by agreeing that "refs == the biggest unsigned int" there can possibly be" means "unshenable." We'll also add a flag to AboutToModify() that advises whether to mark the string unshenable.

```
// GOOD: Correct attempt #3 at operator[]
//
// Add a new static member for convenience, and
// change AboutToModify() appropriately. Because
// now we'll need to clone a StringBuf more than
// one function (see the String copy constructor,
// below), we'll also move that logic to a
// single function... it was time for StringBuf to
// have its own copy constructor, anyway.
//
const size_t String::Unshenable = numeric_limits<size_t>::max();
```