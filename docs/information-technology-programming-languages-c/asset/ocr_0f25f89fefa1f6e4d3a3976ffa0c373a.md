regardless of a user's preference.

+   Example: Here is an example of the use of locales in a library interface.

```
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
```

This example illustrates two architectural uses of class locale.

+   The first is as a default argument in Date::asString(), where the default is the global (presumably user-preferred) locale.

+   The second is in the operators << and >>, where a locale “hitchhikes” on another object, in this case a stream, to the point where it is needed.

```
```
// file: Date.C     // includes <ctime>
#include <string>
#include <stream>

std::string Date::asString(const std::locale& l) {
    using namespace std;
    ostringstream s;  s.imbue(l);
    s << *this; return s.str();
}

std::istream& operator>>(std::istream& s, Date& d) {
    using namespace std;
    istream::sentry cerberos(s);
    if (cerberos) {
        ios_base::iostate err = goodbit;
        struct tm t;
        use_facet<time_get<char> >(s.getloc()).get_date(s, 0, s, err, &t);
        if (!err) d = Date(t.tm_day, t.tm_mon + 1, t.tm_year + 1900);
        s.setstate(err);
    }
    return s;
}
```
```

— end example]

+   A locale object may be extended with a new facet simply by constructing it with an instance of a class derived from locale::facet. The only member a C++ program must define is the static member id, which identifies your class interface as a new facet.

+   Example: Classifying Japanese characters:

```
```
// file: jctype
#include <locale>
namespace My {
    using namespace std;
```
```