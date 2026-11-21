```
static constexpr int32_t scaling_factor = 256; // 8 fractional bits (2^8 =
256)
};

int main() {
// Initialize fixed-point numbers representing temperatures
FixedPoint temp1(22.75); // 22.75 degrees Celsius
FixedPoint temp2(18.5); // 18.5 degrees Celsius

// Perform arithmetic operations
FixedPoint sum = temp1 + temp2;
FixedPoint diff = temp1 - temp2;

FixedPoint product = temp1 * FixedPoint(2.0); // Multiply by 2
(scaling adjustment handled automatically)

FixedPoint quotient = temp1 / FixedPoint(1.5); // Divide by 1.5

// Output the results
std::cout << "Sum: "; sum.print();
```