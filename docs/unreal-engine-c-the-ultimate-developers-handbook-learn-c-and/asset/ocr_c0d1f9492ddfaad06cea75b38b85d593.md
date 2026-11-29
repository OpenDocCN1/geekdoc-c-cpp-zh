```
std::cout << "Creating an A object dynamically:\\n\\n";

A* a_dyn = new A(42, 9.587f);
a_dyn->PrintData();
delete a_dyn;

std::cout << std::endl;

system("pause");
}
```

```
A::A() { std::cout << "A()\\n"; }
A::A(int i_data, float f_data): int_data(i_data), float_data(f_data) {
std::cout << "A()\\n"; }
void A::F(std::string message) { std::cout << "A message: " <<
message << std::endl; }
void A::PrintData() { std::cout << "Int Data: " << int_data << " Float
Data: " << float_data << std::endl; }
```

The output for the above program is shown below.