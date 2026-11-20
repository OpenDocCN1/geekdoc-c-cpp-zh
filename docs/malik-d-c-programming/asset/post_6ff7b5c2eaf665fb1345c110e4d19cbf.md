
```cpp
// of a candidate. It overloads the assignment operator
// and relational operators for comparison.
////////////////////////////////////////////////
#include <string>
#include "personType.h"
const int NO_OF_REGIONS = 4;
class candidateType: public personType
{
public:
const candidateType& operator=(const candidateType&);
//Overload the assignment operator for objects of the
//type candidateType.

const candidateType& operator=(const personType&);
//Overload the assignment operator for objects so that
//the value of an object of type personType can be
//assigned to an object of type candidateType.

void updateVotesByRegion(int region, int votes);
//Function to update the votes of a candidate for a
//particular region.
//Postcondition: Votes for the region specified by
    //the parameter are updated by adding
    //the votes specified by the parameter
    //votes.
//

void setVotes(int region, int votes);
//Function to set the votes of a candidate for a
//particular region.
//Postcondition: Votes for the region specified by
    //the parameter region are set to the votes
    //specified by the parameter votes.
//

void calculateTotalVotes();
//Function to calculate the total votes received by a
//candidate.
//Postcondition: The votes in each region are added
    //and assigned to totalVotes.
//

int getTotalVotes() const;
//Function to return the total votes received by a
//candidate.
//Postcondition: The value of totalVotes is returned.
//

void printData() const;
//Function to output the candidate's name, the votes
//received in each region, and the total votes received.
```

candidateType();
//Default constructor.
//Postcondition: Candidate's name is initialized to
// blanks, the number of votes in each
// region, and the total votes are
// initialized to 0.
//Overload the relational operators.
bool operator==(const candidateType& right) const;
bool operator!=(const candidateType& right) const;
bool operator<=(const candidateType& right) const;
bool operator<(const candidateType& right) const;
bool operator>=(const candidateType& right) const;
bool operator>(const candidateType& right) const;
private:
int votesByRegion[NO_OF_REGIONS]; //array to store the
//votes received in
//each region
int totalVotes; //variable to store the total votes
};

Figure 18-39 shows the UML diagram of the class candidateType.

![](img/aa84ba351d82a9d82a66bc1df372151c_1372_0.png)

FIGURE 18-39 UML class diagram of class candidateType

The definitions of the functions of the class candidateType are given next.

To set the votes of a particular region, the region number and the number of votes are passed as parameters to the function setVotes. Because an array index starts at 0, region 1 corresponds to the array component at position 0, and so on. Therefore, to set the value of the correct array component, 1 is subtracted from the region. The definition of the function setVotes is:

```cpp
void candidateType::setVotes(int region, int votes)
{
    votesByRegion[region - 1] = votes;
}
```

To update the votes for a particular region, the region number and the number of votes for that region are passed as parameters. The votes are then added to the region's previous value. The definition of the function updateVotesByRegion is:

```cpp
void candidateType::updateVotesByRegion(int region, int votes)
{
    votesByRegion[region - 1] = votesByRegion[region - 1] + votes;
}
```

The definitions of the functions calculateTotalVotes, getTotalVotes, printData, and the default constructor are quite straightforward and are given next.

```cpp
void candidateType::calculateTotalVotes()
{
    int i;
    totalVotes = 0;
    for (i = 0; i < NO_OF_REGIONS; i++)
        totalVotes += votesByRegion[i];
}
```

```cpp
int candidateType::getTotalVotes() const
{
    return totalVotes;
}
```

```cpp
void candidateType::printData() const
{
    cout << left
         << setw(8) << firstName << " "
         << setw(8) << lastName << " ";
    cout << right;
    for (int i = 0; i < NO_OF_REGIONS; i++)
        cout << setw(8) << votesByRegion[i] << " ";
    cout << setw(7) << totalVotes << endl;
}
```

```cpp
candidateType::candidateType()
{
   for (int i = 0; i < NO_OF_REGIONS; i++)
      votesByRegion[i] = 0;

   totalVotes = 0;
}
```

To overload the relational operators for the class candidateType, the names of the candidates are compared. For example, two candidates are the same if they have the same name. The definitions of these functions are similar to the definitions of the functions to overload the relational operators for the class personType and are given next.

```cpp
bool candidateType::operator==(const candidateType& right) const
{
   return (firstName == right.firstName
      && lastName == right.lastName);
}
```

```cpp
bool candidateType::operator!=(const candidateType& right) const
{
   return (firstName != right.firstName
      || lastName != right.lastName);
}
```

```cpp
bool candidateType::operator<=(const candidateType& right) const
{
   return (lastName == right.lastName &&
      (lastName <= right.lastName &&
      firstName <= right.firstName));
}
```

```cpp
bool candidateType::operator<(const candidateType& right) const
{
   return (lastName < right.lastName ||
      (lastName == right.lastName &&
      firstName < right.firstName));
}
```

```cpp
bool candidateType::operator>=(const candidateType& right) const
{
   return (lastName >= right.lastName ||
      (lastName == right.lastName &&
      firstName >= right.firstName));
}
```

```cpp
bool candidateType::operator>(const candidateType& right) const
{
   return (lastName > right.lastName ||
      (lastName == right.lastName &&
      firstName > right.firstName));
}
```

```cpp
const candidateType& candidateType::operator= (const candidateType& right)
{
    if (this != &right) // avoid self-assignment
    {
        firstName = right.firstName;
        lastName = right.lastName;
        for (int i = 0; i < NO_OF_REGIONS; i++)
            votesByRegion[i] = right.votesByRegion[i];
        totalVotes = right.totalVotes;
    }
    return * this;
}
```

```cpp
const candidateType& candidateType::operator= (const personType& right)
{
    firstName = right.getFirstName();
    lastName = right.getLastName();
    return * this;
}
```

## MAIN PROGRAM

Now that the class candidateType has been designed and implemented, we focus on designing the main program.

Because there are six candidates, we create a list, candidateList, containing six components of type candidateType. The first thing that the program should do is read each candidate's name from the file candData.txt into the list candidateList. Then, we sort candidateList.

The next step is to process the voting data from the file voteData.txt, which holds the voting data. After processing the voting data, the program should calculate the total votes received by each candidate and print the data, as shown previously. Thus, the general algorithm is:

- 1. Read each candidate's name into candidateList.
- 2. Sort candidateList.
- 3. Process the voting data.
- 4. Calculate the total votes received by each candidate.
- 5. Print the results.

The following statement creates the object candidateList.

```cpp
unorderedArrayListType<candidateType> candidateList( NO_OF_CANDIDATES );
```

Figure 18-40 shows the object candidateList. Every component of the array list is an object of type candidateType.

![](img/aa84ba351d82a9d82a66bc1df372151c_1376_0.png)

## FIGURE 18-40 candidateList

In Figure 18-40, the array votesByRegion and the variable totalVotes are initialized to 0 by the default constructor of the class candidateType. To save space, whenever needed, we will draw the object candidateList, as shown in Figure 18-41.

![](img/aa84ba351d82a9d82a66bc1df372151c_1376_1.png)

## FIGURE 18-41 candidateList

The first thing that the program must do is read the candidates’ names into candidateList. Therefore, we write a function to accomplish this task. The file candData.txt is opened in the function main. The names of the input file and candidateList are, therefore, passed as parameters to the function fillNames. Because the member variable list of the object candidateList is protected, it cannot be accessed directly. We, therefore, create an object temp of type candidateType to store the candidates’ names and use the function insertEnd (of list) to store each candidate’s name in the object candidateList. The definition of the function fillNames follows:

```cpp
void fillNames(ifstream& inFile,
               unorderedArrayListType<candidateType>& cList)
{
    string firstN;
    string lastN;
    int i;
    candidateType temp;

    for (i = 0; i < NO_OF_CANDIDATES; i++)
    {
        inFile >> firstN >> lastN;
        temp.setName(firstN, lastN);
        cList.insertEnd(temp);
    }
}
```

Figure 18-42 shows the object candidateList after a call to the function fillNames.
