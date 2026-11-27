```
int main() {
    using namespace std;
    cin.imbue(locale("")); // the user's preferred locale
    cout.imbue(locale::classic());
    double f;
    while (cin >> f) cout << f << endl;
    return (cin.fail() ? 1 : 0);
}
```

In a European locale, with input 3.456,78, output is 3456.78. — end example]

5 This can be important even for simple programs, which may need to write a data file in a fixed format, regardless of a user's preference.

6 [Example: Here is an example of the use of locales in a library interface.

```
// file: Date.h
#include <iosfwd>
#include <string>
#include <locale>

class Date {
public:
    Date(unsigned day, unsigned month, unsigned year);
    std::string asString(const std::locale& = std::locale());
};

std::istream& operator>>(std::istream& s, Date& d);
std::ostream& operator<<(std::ostream& s, Date d);
```

7 This example illustrates two architectural uses of class Locale.

8 The first is as a default argument in Date::asString(), where the default is the global (presumably user-preferred) locale.

9 The second is in the operators << and >>, where a locale "hitchhikes" on another object, in this case a stream, to the point where it is needed.

```
// file: Date.C
#include "Date.h" // includes <ctime>
#include <string>
std::string Date::asString(const std::locale& l) {
    using namespace std;
    ostringstream s; s.imbue(l);
    s << *this; return s.str();
}

std::istream& operator>>(std::istream& s, Date& d) {
    using namespace std;
    istream::sentry cerberos(s);
    if (cerberos) {
        ios_base::iostate err = goodbit;
        struct tm t;
        use_facet<time_get<char> >(s.getloc()).get_date(s, 0, s, err, &t);
        if ((err & d == Date(t.tm_day, t.tm_mon + 1, t.tm_year + 1900);
        s.setstate(err);
    }
    return s;
}
```