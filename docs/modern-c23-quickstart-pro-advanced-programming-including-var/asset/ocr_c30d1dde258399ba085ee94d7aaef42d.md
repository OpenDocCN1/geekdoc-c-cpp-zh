```
return FixedPoint(raw__value + other.raw__value);
}

FixedPoint operator-(const FixedPoint& other) const {

return FixedPoint(raw__value - other.raw__value);
}

void print() const {

std::cout << std::round(to_double() * 10) / 10 << std::endl; // Rounding to nearest 0.1 degree
}

private:

int32_t raw__value;

static constexpr int32_t scaling_factor = 256; // Scaling factor for
fixed-point representation
};

int main() {
```