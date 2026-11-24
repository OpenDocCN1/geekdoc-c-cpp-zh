# Table 12.2: The application areas of constexpr, constexpr, and constinit.

| Keyword | Function | Local variable | Global variable | Local static variable |
|---|---|---|---|---|
| constexpr | ✓ | ✓ | ✓ | ✓ |
| consteval | ✓ | | | |
| constinit | | | ✓ | ✓ |

# 12.6.1 The static initialization order problem

Asserting that a variable is initialized at compile-time is valuable in the case you are fighting with what is called the static initialization problem. Consider the code in Listing 12.23.

```
struct Air {
Air(int amount)
: _amount(amount)
{
}

void Consume(int v) { _amount -= v; }
int Available() const { return _amount; }

private:
int _amount;
};

struct Human {
Human(int breath);
};

Air air(9); 1 Create global air object
Human human(5); 2 Create global human object

Human::Human(int breath)
{
air.Consume(breath); 3 Depends on air
}
```