using the "close" function. If the file cannot be opened, we print an error message to the console.

# ## Error Handling

When working with files, it is important to handle errors that may occur while reading or writing data to files. We can use the "fail" function to check if an error has occurred while reading or writing data to a file.

Example of error handling:

```
```cpp
#include <iostream>
#include <fstream>
using namespace std;
int main() {
	ifstream inFile;
	int num;
	inFile.open("input.txt");
	if (inFile.fail()) {
		cout << "Unable to open file." << endl;
		return 1;
	}
	while (inFile >> num) {
		cout << num << endl;
	}
	inFile.close();
	return 0;
}
```
```

In the above given sample program, we create an object of the ifstream class called "inFile". We also create an integer variable called "num" to store the data we read from the file. We then use the "open" function to open a file called "input.txt" for reading. If the file cannot be opened, we print an error message to the console and return from the program using the "return 1" statement. If the file is opened successfully, we use a while loop