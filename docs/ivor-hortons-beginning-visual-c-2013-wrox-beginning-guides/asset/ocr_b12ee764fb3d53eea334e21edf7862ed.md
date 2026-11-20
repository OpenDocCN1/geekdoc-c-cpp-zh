```
Person person {getPerson()};

string number;
std::cout << "Enter the phone number for " << person.getName() << ": ";
getline(std::cin, number);
return std::make_pair(std::move(person), std::move(number));
}

// Add a new entry to a phone book
void addEntry(PhoneBook& book)
{
    auto pr = book.insert(inputEntry());

    if (pr.second)
        std::cout << "Entry successful." << std::endl;
    else
    {
        std::cout << "Entry exists for " << pr.first->first.getName()
                  << ". The number is " << pr.first->second << std::endl;
    }
}

// List the contents of a phone book
void listEntries(const PhoneBook& book)
{
    if (book.empty())
    {
        std::cout << "The phone book is empty." << std::endl;
        return;
    }

    std::cout << std::setiosflags(std::ios::left); // Left justify output
    for (const auto& entry : book)
    {
        std::cout << std::setw(30) << entry.first.getName()
                  << std::setw(12) << entry.second << std::endl;
    }
    std::cout << std::resetiosflags(std::ios::right); // Right justify output
}

// Retrieve an entry from a phone book
void getEntry(const PhoneBook& book)
{
    Person person {getPerson()};
    auto iter = book.find(person);

    if (iter == book.end())
        std::cout << "No entry found for " << person.getName() << std::endl;
    else
        std::cout << "The number for " << person.getName()
                  << " is " << iter->second << std::endl;
}

// Delete an entry from a phone book
void deleteEntry(PhoneBook& book)
{
    Person person {getPerson()};
```