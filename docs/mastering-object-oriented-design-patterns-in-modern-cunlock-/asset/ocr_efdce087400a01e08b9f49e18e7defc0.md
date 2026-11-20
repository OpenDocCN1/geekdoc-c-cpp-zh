```
std::vector<char> compress(const std::vector<char>& data) const override {
// Implement ZIP compression algorithm here.
// std::vector<char> result;
// [Compression logic...]
return result;
}
};
```

```
// Alternative strategy for a different algorithm.
class RarCompression : public ICompressionStrategy {
public:
std::vector<char> compress(const std::vector<char>& data) const override {
// Implement RAR compression algorithm here.
std::vector<char> result;
// [Compression logic...]
return result;
}
};
```

```
// Context class that utilizes a compression strategy.
class Compressor {
private:
std::unique_ptr<ICompressionStrategy> strategy_;

public:
explicit Compressor(std::unique_ptr<ICompressionStrategy> strategy)
: strategy_(std::move(strategy)) {}

std::vector<char> compressData(const std::vector<char>& data) const {
return strategy_->compress(data);
}

// Allows dynamic strategy switching.
void setStrategy(std::unique_ptr<ICompressionStrategy> strategy) {
strategy_ = std::move(strategy);
}
};
```

```
int main() {
std::vector<char> rawData{'a', 'b', 'c', 'd'};
Compressor compressor(std::make_unique<ZipCompression>());
```