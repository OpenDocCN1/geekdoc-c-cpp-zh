
ensures that the variable is initialized only once and incremented after each instantiation of a new object.

```cpp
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
        cout << "Id:\t" << getId() << endl;
        cout << "Birthday:\t" << getBirthday() << endl;
        cout << "Address:\t" << pContact->getAddress() << endl;
        cout << "Phone:\t" << pContact->getPhone() << endl;
        cout << "Email:\t" << pContact->getEmail() << endl;
    }

    Personnel(char *cName, char *cBirthday, char *cAddress,
             char *cPhone, char *cEmail) { // constructor
        static int idCounter = 0;
        setName(cName); // set Name
        setId(idCounter); // set Id by a self-incremental counter
        idCounter++; // increment the ID generator;
        setBirthday(cBirthday); // set Birthday
        pContact = new Contact(cAddress, cPhone, cEmail);
    }

    virtual ~Personnel() { // destructor
        delete pContact; // delete the object linked to pContact
        pContact = NULL; // Make sure pContact not point to an object
    }
};

class Employee : public Personnel { // inherit from Personnel
private:
    char cDepartment[75];
    float fSalary;
    char cRank[75];
public:
    void setDepartment(char *cDepartment) { strcpy(this->cDepartment, cDepartment); }
    void setSalary(float fSalary) { this->fSalary = fSalary; }
    virtual void setRank(char *cRank) { strcpy(this->cRank, cRank); }
    char *getDepartment() { return cDepartment; }
    float getSalary() { return fSalary; }
    virtual char *getRank() { return cRank; }
    void display() {
        Personnel::display();
        cout << "EMPLOYEE" << endl;
        cout << "Department:\t" << getDepartment() << endl;
        cout << "Salary:\t\t" << getSalary() << endl;
        cout << "Rank:\t\t" << getRank() << endl;
    }

    Employee(char *cName, char *cBirthday, char *cAddress, char *cPhone,
             char *cEmail, char *cDepartment, float fSalary, char *cRank)
        : Personnel(cName, cBirthday, cAddress, cPhone, cEmail)
    {
        setDepartment(cDepartment);
        setSalary(fSalary);
        setRank(cRank);
    }
    virtual ~Employee() { // destructor
        delete pContact; // delete the object linked to pContact
        pContact = NULL; // Make sure pContact does not point to any object
    }
};

class Faculty : public Employee { // inherit from Employee
private:
    char cResearch[75];
public:
    virtual void setResearch(char *cResearch) {
        strcpy(this->cResearch, cResearch);
    }
    char* getResearch() { return cResearch; }
    virtual void display() {
        Employee::display();
        cout << "FACULTY" << endl;
        cout << "Research\t" << getResearch() << endl;
    }
    Faculty(char *cName, char *cBirthday, char *cAddress, char *cPhone,
            char *cEMail, char *cDepartment, float fSalary, char *cRank, char
            *cResearch)
        : Employee(cName, cBirthday, cAddress, cPhone, cEMail,
                   cDepartment, fSalary, cRank)
    {
        setResearch(cResearch);
    }
    virtual ~Faculty() { // destructor
        delete pContact; // delete the object linked to pContact
        pContact = NULL; // Make sure pContact does not point to any object
    }
};

class ConsultingCo { // not inherit from a class
private:
    char division[30];
    float wage;
public:
    virtual void display() {
        cout << "ConsultingCo" << endl;
        cout << "Division: " << getDivision() << endl;
        cout << "Wage: " << getWage() << endl;
    }
    char* getDivision() {
        return division;
    }
    void setDivision(char *division_) {
        strcpy(this->division, division_);
    }
    float getWage() {
        return wage;
    }
    void setWage(float wage_) {
        this->wage = wage_;
    }
    ConsultingCo(char *division_, float wage_) {
        setDivision(division_);
        setWage(wage_);
    }
};

// multiple inheritance: Consultant class inherit from two classes
class Consultant : public Employee, public ConsultingCo {
private:
    int hours;
public:
    virtual void display() {
        Employee::display();
        ConsultingCo::display();
        cout << "Consultant" << endl;
        cout << "Hours: " << getHours() << endl;
    }
    int getHours() { return hours; }
    void setHours(int hours_) { this->hours = hours_; }
    Consultant(char *cName, char *birthday, char *cAddress, char
               *cPhone, char *cEmail, char *cDepartment, float fSalary, char *
               cRank, char *division_, float wage_, int hours_)
        : Employee(cName, cBirthday, cAddress, cPhone, cEmail,
                   cDepartment, fSalary, cRank), ConsultingCo(division_, wage_) {
        setHours(hours_);
    }
    virtual ~Consultant() { // destructor
        delete pContact; // delete the object linked to pContact
        pContact = NULL; // Make sure pContact does not point to any object
    }
};

class PersonnelNode { // This is a container class
private:
    Personnel *pNode; // It contains a Personnel class
    PersonnelNode *pNext; // pointer used to form a linked list
public:
    void setNode(Personnel *pNode) { this->pNode = pNode; }
    void setNext(PersonnelNode *pNext) { this->pNext = pNext; }
    Personnel *getNode() { return pNode; }
    PersonnelNode* getNext() { return pNext; }

    PersonnelNode() { // constructor
        pNode = NULL;
        pNext = NULL;
    }
};

PersonnelNode *head = NULL; // declare a global pointer variable head

// Forward declaration of global functions outside any class
int main(); // The main function
void menu(); // display main choices
void branching(char); // branch to the chosen function
void sub_menu(); // display different insertion options
void insert(); // call sub_menu() and branch to chosen function
int insert_personnel(); // insert a personnel node
int insert_employee(); // insert an employee node
int insert_faculty(); // insert a faculty node
int insert_consultant();
void remove(); // call remove function
void display_all(); // display members in all nodes in the linked list
void display_node(Personnel*, int); // display the members in one node

int main() { // main function is the entry point of the program
    char ch;
    cout << "CLASSES INHERITANCE, HIERARCHY AND POLYMORPHISM" << endl;
    cout << "*******************************" << endl;
    do {
        menu(); // display choices
        cin >> ch; // enter a choice from the keyboard
        ch = tolower(ch); // convert to lower case
        branching(ch); // branch to the chosen function
    } while (ch != 'q'); // 'q' for quit
    return 0;
}

void menu() {
    cout << endl << endl << "MENU" << endl;
    cout << "-----" << endl;
    cout << "i: Insert a new entry." << endl;
    cout << "d: display all entries." << endl;
    cout << "r: remove an entry." << endl;
    cout << "q: Quit the program." << endl;
    cout << endl << "Please enter your choice (i, d, r, or q) --> ";
}

void branching(char c) { // branch to chosen function
    switch(c) {
    case 'i': insert();
        break;
    case 'd': display_all();
        break;
    case 'r': remove();
        break;
    case 'q': cout << endl << "@Exiting the program....." << endl;
        cin.get(); //type any key.
        break;
    default: cout << endl << "@ERROR - Invalid input." << endl;
        cout << "@Try again....." << endl;
    }
}

void sub_menu() { // display insertion options
    cout << endl << endl << "INSERTION SUB-MENU" << endl;
    cout << "---------------------" << endl;
    cout << "p: insert a personnel entry." << endl;
    cout << "e: insert an employee entry." << endl;
    cout << "f: insert a faculty entry." << endl;
    cout << "c: insert a consultant entry." << endl;
    cout << "q: Quit insertion and back to main menu." << endl;
    cout << endl << "Please enter your choice (p, e, f, c, or q) --> ";
}

// insert() is the umbrella insertion function that calls different
// insertion functions according to the selection in the sub-menu.
void insert() {
    char ch;
    cout << endl << "@Insertion module............";
    do {
        sub_menu();
        cin >> ch;
        ch = tolower(ch);
        switch(ch) {
        case 'p': if(insert_personnel() != 0)
            cout << "@INSERTION FAILED." << endl;
```
