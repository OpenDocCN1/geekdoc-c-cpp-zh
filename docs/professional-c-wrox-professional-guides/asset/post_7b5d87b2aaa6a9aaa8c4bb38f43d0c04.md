
## strings

You can think of a string as a sequential container of characters. Thus, it shouldn't be surprising to learn that the C++ string is a full-fledged sequential container. It contains begin() and end() methods that return iterators into the string, insert(), push_back() and erase() methods, size(), empty(), and all the rest of the sequential container basics. It resembles a vector quite closely, even providing methods reserve() and capacity(). However, unlike vectors, strings are not required to store their elements contiguously in memory.

> The C++ string is actually a typedef of a char instantiation of the basic_string template class. However, we refer to string for simplicity. The discussion here applies equally to wstring and other instantiations of the basic_string template.

You can use string as an STL container just as you would use vector. Here is an example:

```cpp
string str1;
str1.insert(str1.end(), 'h');
str1.insert(str1.end(), 'e');
str1.insert(str1.end(), 'l');
str1.insert(str1.end(), 'l');
str1.insert(str1.end(), 'o');
for (auto it = str1.cbegin(); it != str1.cend(); ++it) {
    cout << *it;
}
cout << endl;
for (auto& letter : str1) {
    cout << letter;
}
cout << endl;
```

*Code snippet from StringContainers/StringExample.cpp*

In addition to the STL sequential container methods, strings provide a whole host of useful methods and friend functions. The string interface is actually quite a good example of a cluttered interface, one of the design pitfalls discussed in Chapter 4. The string class is discussed in much more detail in Chapter 14, but this section showed you how strings can be used as STL containers.

## Streams

Input and output streams are not containers in the traditional sense: They do not store elements. However, they can be considered sequences of elements, and as such share some characteristics with the STL containers. C++ streams do not provide any STL-related methods directly, but the STL supplies special iterators called `istream_iterator` and `ostream_iterator` that allow you to “iterate” through input and output streams. Chapter 17 explains how to use them.

## bitset

The `bitset` is a fixed-length abstraction of a sequence of bits. A bit can represent only two values, 1 and 0, which can be referred to as on/off, true/false, etc. The `bitset` also uses the terminology _set_ and _unset_. You can toggle or flip a bit from one value to the other.

The `bitset` is not a true STL container: it’s of fixed size, it’s not templatized on an element type, and it doesn’t support iteration. However, it’s a useful utility, which is often lumped with the containers, so we provide a brief introduction here. The Standard Library Reference resource on the website contains a thorough summary of the `bitset` operations.

### bitset Basics

The `bitset`, defined in the `<bitset>` header file, is templatized on the number of bits it stores. The default constructor initializes all fields of the `bitset` to 0. An alternative constructor creates the `bitset` from a string of 0 and 1 characters.

You can adjust the values of the individual bits with the `set()`, `reset()`, and `flip()` methods, and you can access and set individual fields with an overloaded `operator[]`. Note that `operator[]` on a non-const object returns a proxy object to which you can assign a Boolean value, call `flip()`, or complement with `~`. You can also access individual fields with the `test()` method.

Additionally, you can stream `bitsets` with the normal insertion and extraction operators. The `bitset` is streamed as a string of 0 and 1 characters.

Here is a small example:

![](img/54b594caaf7430c479dc1b5dd490a4e6_483_0.png)

```cpp
bitset<10> myBitset;
myBitset.set(3);
myBitset.set(6);
myBitset[8] = true;
myBitset[9] = myBitset[3];
if (myBitset.test(3)) {
    cout << "Bit 3 is set!" << endl;
}
cout << myBitset << endl;
```

Code snippet from BitsetBasics/BitsetBasics.cpp

The output is:

```
Bit 3 is set!
1101001000
```

Note that the leftmost character in the output string is the highest numbered bit. This corresponds to our intuitions about binary number representations, where the low-order bit representing 2^0 = 1 is the rightmost bit in the printed representation.

## Bitwise Operators

In addition to the basic bit manipulation routines, the `bitset` provides implementations of all the bitwise operators: `&`, `|`, `^`, `~`, `<<`, `>>`, `|=`, `^=`, `<<=`, and `>>=`. They behave just as they would on a "real" sequence of bits. Here is an example:

```cpp
auto str1 = "001001100";
auto str2 = "000011100";
bitset<10> bitsOne(str1);
bitset<10> bitsTwo(str2);
auto bitsThree = bitsOne & bitsTwo;
cout << bitsThree << endl;
bitsThree <<= 4;
cout << bitsThree << endl;
```

The output of the program is:

```
000001100
001100000
```

## bitset Example: Representing Cable Channels

One possible use of `bitsets` is tracking channels of cable subscribers. Each subscriber could have a `bitset` of channels associated with his or her subscription, with set bits representing the channels to which he or she actually subscribes. This system could also support "packages" of channels, also represented as `bitsets`, which represent commonly subscribed combinations of channels.

The following CableCompany class is a simple example of this model. It uses two maps, each of `string`/`bitset`, storing the cable packages as well as the subscriber information.

```cpp
using std::map;
using std::bitset;
using std::string;
using std::out_of_range;
const int kNumChannels = 10;
class CableCompany
{
    public:
    CableCompany() { }
    // Adds the package with the specified channels to the database
    void addPackage(const string& packageName,
    const bitset<kNumChannels>& channels);
    // Removes the specified package from the database
    void removePackage(const string& packageName);
    // Adds customer to database with initial channels found in package
    // Throws out_of_range if the package name is invalid.
    void newCustomer(const string& name, const string& package)
    throw(out_of_range);
    // Add customer to database with initial channels specified
    // in channels
    void newCustomer(const string& name,
                     const bitset<kNumChannels>& channels);
    // Adds the channel to the customers profile
    void addChannel(const string& name, int channel);
    // Removes the channel from the customer profile
    void removeChannel(const string& name, int channel);
    // Adds the specified package to the customers profile
    void addPackageToCustomer(const string& name,
                              const string& package);
    // Removes the specified customer from the database
    void deleteCustomer(const string& name);
    // Retrieves the channels to which this customer subscribes
    // Throws out_of_range if name is not a valid customer
    bitset<kNumChannels> getCustomerChannels(const string name)
        throw(out_of_range);

protected:
    typedef map<string, bitset<kNumChannels> > MapType;
    MapType mPackages, mCustomers;
};
```

Code snippet from CableCompany/CableCompany.cpp

Here are the implementations of the preceding methods, with comments explaining the code:

```cpp
void CableCompany::addPackage(const string& packageName,
                              const bitset<kNumChannels>& channels)
{
    // Just make a key/value pair and insert it into the packages map.
    mPackages.insert(packageName, channels));
}

void CableCompany::removePackage(const string& packageName)
{
    // Just erase the package from the package map.
    mPackages.erase(packageName);
}

void CableCompany::newCustomer(const string& name, const string& package)
    throw(out_of_range)
{
    // Get a reference to the specified package.
    auto it = mPackages.find(package);
    if (it == mPackages.end())
    {
        // That package doesn't exist. Throw an exception.
        throw out_of_range("Invalid package");
    }
    else
    {
        // Create the account with the bitset representing that package.
        // Note that "it" refers to a name/bitset pair. The bitset is the
        // second field.
        mCustomers.insert(name, it->second);
    }
}
```
