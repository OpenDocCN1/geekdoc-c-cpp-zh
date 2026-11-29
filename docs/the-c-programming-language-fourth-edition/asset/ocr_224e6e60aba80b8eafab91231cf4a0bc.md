Worse, the precondition testing (or invariant testing) can easily get
dispersed in other code and thus be harder to spot and easier to get wrong.
What we would like is a recognizable mechanism for checking assertions.
What follows here is a (possibly slightly overelaborate) mechanism for
expressing a variety of assertions and a variety of responses to failures.
First, I define mechanisms for deciding when to test and deciding what to
do if an assertion fails:

```
namespace Assert {
enum class Mode { throw_, terminate_, ignore_ };
constexpr Mode current_mode = CURRENT_MODE;
constexpr int current_level = CURRENT_LEVEL;
constexpr int default_level = 1;
constexpr bool level(int n)
{ return n<=current_level; }
struct Error : runtime_error {
Error(const string& p) :runtime_error(p) {}
};
// ...
}
```

The idea is to test whenever an assertion has a “level” lower than or equal
to current_level. If an assertion fails, current_mode is used to choose
among three alternatives. The current_level and cur-ptg10564057
rent_mode are constants because the idea is to generate no code
whatsoever for an assertion unless we have made a decision to do so.