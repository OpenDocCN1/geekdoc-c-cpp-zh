number at the beginning of the array, end of the array, middle of the array, or at any position in the array.

+   2. Write a function named countNum2s that takes as input an array of integers and an integer that specifies how many entries are in the array. The function should return the number of 2's in the array. Test your function with arrays of different length and with varying number of 2's.

+   3. Write a function named swapFrontBack that takes as input an array of integers and an integer that specifies how many entries are in the array. The function should swap the first element in the array with the last element in the array. The function should check if the array is empty to prevent errors. Test your function with arrays of different length and with varying front and back numbers.

+   4. The following code creates a small phone book. An array is used to store a list of names and another array is used to store the phone numbers that go with each name. For example, Michael Myers' phone number is 333-8000 and Ash Williams' phone number is 333-2323. Write the function LookupName as the code properly looks up and returns the phone number for the input target name.

```
int main()
{
    using namespace std;
    string names[] = {"Michael Myers",
                      "Ash Williams",
                      "Jack Torrance",
                      "Freddy Krueger"};
    string phoneNumbers[] = {"333-8000","333-2323",
                             "333-6150","379-970"};
    string targetName, targetPhone;
    char c;
    do
    {
        cout << "Enter a name to find the "
             << "corresponding phone number."
             << endl;
        getline(cin, targetName);
        targetPhone = lookupName(targetName,
                                 names, phoneNumbers, 4);
        if (targetPhone.length() > 0)
        {
            cout << "The number is: "
                 << targetPhone << endl;
        }
        else
        {
            cout << "Name not found. "
                 << endl;
        }
        cout << "Look up another name? (y/n)"
             << endl;

```