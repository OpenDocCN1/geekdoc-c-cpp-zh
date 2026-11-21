```
void control_temperature(const FixedPoint& current_temp, const FixedPoint& target_temp) {
FixedPoint error = target_temp - current_temp;
FixedPoint adjustment = error * FixedPoint(0.1); // Adjust temperature
based on error
std::cout << "Adjustment needed: "; adjustment.print();
}
```

```
int main() {
FixedPoint current_temp(21.5); // Current temperature in degrees
Celsius
FixedPoint target_temp(23.0); // Target temperature in degrees Celsius
control_temperature(current_temp, target_temp);
return 0;
}
```