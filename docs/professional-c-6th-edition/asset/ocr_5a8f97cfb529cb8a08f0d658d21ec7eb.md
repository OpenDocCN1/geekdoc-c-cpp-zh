```
private:
// Retrieves the channels for a customer. (non-const)
// Throws invalid_argument if the customer is unknown.
// std::bitset<NumChannels> getCustomerChannelsHelper(
//     const std::string& name);

using MapType = std::map<std::string, std::bitset<NumChannels>>;
MapType m_packages, m_customers;
});
```

Here are the implementations of all member functions, with comments explaining the code:

```
void CableCompany::addPackage(const string& packageName,
                              const bitset<NumChannels>& channels)
{
    m_packages.emplace(packageName, channels);
}

void CableCompany::addPackage(const string& packageName,
                              const string& channels)
{
    addPackage(packageName, bitset<NumChannels>{ channels });
}

void CableCompany::removePackage(const string& packageName)
{
    m_packages.erase(packageName);
}

const bitset<CableCompany::NumChannels>& CableCompany::getPackage(
    const strings packageName) const
{
    // Get an iterator to the specified package.
    // (auto it = m_packages.find(packageName); it == end(m_packages)) {
    //     // Found package. Note that 'it' is an iterator to a name/bitset pair.
    //     // The bitset is the second field.
    //     return it->second;
    }

    throw out_of_range { format("Invalid package '{}.", packageName) };
}

void CableCompany::newCustomer(const string& name, const string& package)
{
    // Get the channels for the given package.
    auto& packageChannels { getPackage(package) };
    // Create the account with the bitset representing that package.
    newCustomer(name, packageChannels);
}

void CableCompany::newCustomer(const string& name,
                               const bitset<NumChannels>& channels)
{
    // Add customer to the customers map.
    if (auto [iter, success] { m_customers.emplace(name, channels) }; !success) {
        // Customer was already in the database. Nothing changed.
        throw invalid_argument { format("Duplicate customer '{}'.", name) };
    }
})
```