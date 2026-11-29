For example, is_valid() might reject dates from before the modern calendar became commonly used.

As is common for such simple concrete types, the definitions of Date's member functions vary between the trivial and the not-too-complicated. For example:

```
inline int Date::day() const
{

return d;
}
```

# Section 16.3.1

# Member Functions

475

```
Date& Date::add_month(int n)
{

if (n==0) return *this;

if (n>0) {
int delta_y = n/12;
// number of whole years
int mm = static_cast<int>(m)+n%12;
// number of months ahead
if (12 < mm) {
```