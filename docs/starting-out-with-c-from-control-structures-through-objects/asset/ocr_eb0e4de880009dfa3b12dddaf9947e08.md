+   42. Write two statements that use a file stream object named people to open a file named people.dat. (Show how to open the file with a member function and at the definition of the file stream object.) The file should be opened for output.

+   43. Write two statements that use a file stream object named pets to open a file named pets.dat. (Show how to open the file with a member function and at the definition of the file stream object.) The file should be opened for input.

+   44. Write two statements that use a file stream object named places to open a file named places.dat. (Show how to open the file with a member function and at the definition of the file stream object.) The file should be opened for both input and output.

+   45. Write a program segment that defines a file stream object named employees. The file should be opened for both input and output (in binary mode). If the file fails to open, the program segment should display an error message.

+   46. Write code that opens the file data.txt for both input and output, but first determines if the file exists. If the file does not exist, the code should create it, then open it for both input and output.

+   47. Write code that determines the number of bytes contained in the file associated with the file stream object dataFile.

+   48. The infoFile file stream object is used to sequentially access data. The program has already read to the end of the file. Write code that rewinds the file.

# True or False

+   49. T F Different operating systems have different rules for naming files.

+   50. T F fstream objects are only capable of performing file output operations.

+   51. T F ofstream objects, by default, delete the contents of a file if it already exists when opened.

+   52. T F ifstream objects, by default, create a file if it doesn't exist when opened.

+   53. T F Several file access flags may be joined by using the | operator.

+   54. T F A file may be opened in the definition of the file stream object.

+   55. T F If a file is opened in the definition of the file stream object, no mode flags may be specified.

+   56. T F A file stream object's fail member function may be used to determine if the file was successfully opened.

+   57. T F The same output formatting techniques used with cout may also be used with file stream objects.

+   58. T F The >> operator expects data to be delimited by whitespace characters.

+   59. T F The getline member function can be used to read text that contains whitespaces.

+   60. T F It is not possible to have more than one file open at once in a program.

+   61. T F Binary files contain unformatted data, not necessarily stored as text.

+   62. T F Binary is the default mode in which files are opened.

+   63. T F The tellp member function tells a file stream object which byte to move its write position to.

+   64. T F It is possible to open a file for both input and output.