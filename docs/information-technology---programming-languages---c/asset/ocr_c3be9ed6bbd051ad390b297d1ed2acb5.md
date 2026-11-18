# Table 140 — error_type values in the C locale (continued)

| Value | Error condition |
| :--- | :--- |
| error_backref | The expression contained an invalid back reference. |
| error_back | The expression contained mismatched [ and ]. |
| error_paren | The expression contained mismatched ( and ). |
| error_brace | The expression contained mismatched { and }. |
| error_badbrace | The expression contained an invalid range in a {} expression. |
| error_range | The expression contained an invalid character range, such as [b-a] in most encodings. |
| error_space | There was insufficient memory to convert the expression into a finite state machine. |
| error_badrepeat | One of *?+{ was not preceded by a valid regular expression. |
| error_complexity | The complexity of an attempted match against a regular expression exceeded a pre-set level. |
| error_stack | There was insufficient memory to determine whether the regular expression could match the specified character sequence. |

# 28.6 Class regex_error

```
class regex_error : public std::runtime_error {
public:
  explicit regex_error(regex_constants::error_type code);
  regex_constants::error_type code() const;
};
```

1 The class regex_error defines the type of objects thrown as exceptions to report errors from the regular expression library.

```
regex_error(regex_constants::error_type ecode);
```

+   2 Effects: Constructs an object of class regex_error.
+   
+   3 Postcondition: ecode == code()

```
regex_constants::error_type code() const;
```

+   4 Returns: The error code that was passed to the constructor.

# 28.7 Class template regex_traits

```
namespace std {
template <class charT>
struct regex_traits {
public:
  typedef charT char_type;
  typedef std::basic_string<charT> string_type;
  typedef std::locale locale_type;
  typedef bitmask_type char_class_type;

  regex_traits();
  static std::size_t length(const char_type* p);
  charT translate(charT c) const;
};
```

§ 28.7