```
```cpp
class Book
{
    friend ostream& operator<<(ostream&, const Book&);
    private:
        string title;
        double price;
    public:
        void setBook(string, double);
};
void Book::setBook(string bookTitle, double pr)
{
    title = bookTitle;
    price = pr;
}
ostream& operator<<(ostream& out, const Book& aBook)
{
    out << aBook.title << " sells for $" << aBook.price;
    return out;
}
```
```

Figure 11-25 The Book class

```
```cpp
class Client
{
    friend ostream& operator<<(ostream&, const Client&);
    private:
        string name;
        double balDue;
    public:
        void setClient(string, double);
};
void Client::setClient(string clientName, double pr)
{
    name = clientName;
    balDue = pr;
}
ostream& operator<<(ostream& out, const Client& aClient)
{
    out << aClient.name << " owes $" << aClient.balDue;
    return out;
}
```
```

Figure 11-26 The Client class

Figure 11-27 shows a main() function that contains several types of arrays. The program in Figure 11-27 is divided into four parts. First, four arrays are created:
» An array named someInts is initialized with three integers.
» An array named someDoubles is initialized with four doubles.