# 23.17.5 Class template duration [time.duration]

A duration type measures time between two points in time (time_points). A duration has a representation which holds a count of ticks and a tick period. The tick period is the amount of time which occurs from one tick to the next, in units of seconds. It is expressed as a rational constant using the template ratio.

```
template <class Rep, class Period = ratio<1>>
class duration {
public:
  using rep = Rep;
  using period = typename Period::type;

private:
  rep rep_; // exposition only
public:
  // 23.17.5.1, construct/copy/destroy
  constexpr duration() = default;
  template <class Rep2>
    constexpr explicit duration(const Rep2& r);
  template <class Rep2, class Period2>
    constexpr duration(const duration<Rep2, Period2>& d);
  // duration(duration) = default;
  duration(const duration&) = default;
  duration(duration&&) = default;
  duration& operator=(const duration&) = default;

  // 23.17.5.2, observer
  constexpr rep count() const;

  // 23.17.5.3, arithmetic
  template <class common_type_t<duration> operator+() const;
  constexpr common_type_t<duration> operator-() const;
  constexpr duration operator++(int);
  constexpr duration operator--(int);
  constexpr duration& operator++();
  constexpr duration& operator--();
  constexpr duration& operator+=(const duration& d);
  constexpr duration& operator-=(const duration& d);

  constexpr duration& operator*=(const rep& rhs);
  constexpr duration& operator/=(const rep& rhs);
  constexpr duration& operator%=(const rep& rhs);
  constexpr duration& operator*=(const duration& rhs);
  constexpr duration& operator/=(const duration& rhs);

  // 23.17.5.4, special values
  static constexpr duration zero();
  static constexpr duration min();
  static constexpr duration max();
};
};
```

Rep shall be an arithmetic type or a class emulating an arithmetic type. If duration is instantiated with a duration type as the argument for the template parameter Rep, the program is ill-formed.

If Period is not a specialization of ratio, the program is ill-formed. If Period::num is not positive, the program is ill-formed.

Members of duration shall not throw exceptions other than those thrown by the indicated operations on their representations.