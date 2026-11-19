ensures that the variable is initialized only once and incremented after each instantiation of a new object.

```
#include <iostream>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>
using namespace std;
class Contact {
private:
    char cAddress[75];
    char cPhone[25];
    char cEmail[75];
public:
    void setAddress(char *cAddress) { strcpy(this->cAddress, cAddress); }
    void setPhone(char *cPhone) { strcpy(this->cPhone, cPhone); }
    void setEmail(char *cEmail) { strcpy(this->cEmail, cEmail); }
    char* getAddress() { return cAddress; }
    char* getPhone() { return cPhone; }
    char* getEmail() { return cEmail; }
    Contact(char *cAddress, char *cPhone, char *cEmail) { // constructor
        setAddress(cAddress);
        setPhone(cPhone);
        setEmail(cEmail);
    }
};
class Personnel {
private:
    char cName[50];
    int iId;
    char cBirthday[11];
protected:
    Contact *pContact;
public:
    void setName(char *cName) { strcpy(this->cName, cName); }
    void setBirthday(char *cBirthday) { strcpy(this->cBirthday, cBirthday); }
    void setId(int iId) { this->iId = iId; }
    char* getName() { return cName; }
    int getId() { return iId; }
    char* getBirthday() { return cBirthday; }
    Contact *getContact() { return pContact; }
    virtual void display() {
        cout << "PERSONNEL" << endl;
        cout << "Name:\t" << getName() << endl;
    }
```