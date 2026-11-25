the representation (e.g., can we represent “January 30, 1066”?), but (if necessary) Date’s constructor can take care of that.

# 9.8 The Date class

So, let’s just put it all together and see what that Date class might look like when we combine all of the ideas/concerns. Where a function’s body is just a . . . comment, the actual implementation is tricky (please don’t try to write those just yet). First we place the declarations in a header Chrono.h:

```
// file Chrono.h

namespace Chrono {

enum class Month {
    jan=1, feb, mar, apr, may, jun, jul, aug, sep, oct, nov, dec
};

class Date {
public:
    class Invalid {};    // to throw as exception

    Date(int y, Month m, int d);    // check for valid date and initialize
    Date();    // default constructor
    // the default copy operations are fine

    // nonmodifying operations:
    int day() const { return d; }
    Month month() const { return m; }
    int year() const { return y; }

    // modifying operations:
    void add_day(int n);
    void add_month(int n);
    void add_year(int n);

private:
    int y;
    Month m;
    int d;
};

bool is_date(int y, Month m, int d);    // true for valid date
```