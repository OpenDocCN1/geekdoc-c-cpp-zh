```
#include
#include // For rounding functions
class FixedPoint {
public:
FixedPoint(int32_t value = 0) : raw_value(value) {}
FixedPoint(double value) {
raw_value = static_cast(value * scaling_factor);
}
double to_double() const {
return static_cast(raw_value) / scaling_factor;
}
FixedPoint operator+(const FixedPoint& other) const {
```