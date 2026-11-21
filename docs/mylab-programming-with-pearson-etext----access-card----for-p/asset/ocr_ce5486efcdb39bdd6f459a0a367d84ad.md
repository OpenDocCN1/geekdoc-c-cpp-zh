![](bbox=[0.085, 0.085, 0.155, 0.155])

The function name close is analogous to open. The classes ifstream and ofstream each have a member function named close. They both “close files,” but they close them in different ways because the files were opened and were manipulated in different ways. We will be discussing more member functions for the classes ifstream and ofstream later in this chapter.

# ### PROGRAMMING TIP Check Whether a File Was Opened Successfully

A call to open can be unsuccessful for a number of reasons. For example, if you open an input file and there is no file with the external name that you specify, then the call to open will fail. When this happens, you might not receive an error message and your program might simply proceed to do something unexpected. Thus, you should always follow a call to open with a test to see whether the call to open was successful and end the program (or take some other appropriate action) if the call to open was unsuccessful.

# **The member function fail**

You can use the member function named fail to test whether a stream operation has failed. There is a fail member function for each of the classes ifstream and ofstream. The fail function takes no arguments and returns a bool value. A call to the fail function for a stream named in_stream would be as follows:

```
in_stream.fail()
```

This is a Boolean expression that can be used to control a while loop or an if-else statement.

You should place a call to fail immediately after each call to open; if the call to open fails, the function fail will return true (that is, the Boolean expression will be satisfied). For example, if the following call to open fails, then the program will output an error message and end; if the call to open succeeds, the fail function returns false, so the program will continue.

```
in_stream.open("stuff.dat");
if (in_stream.fail())
{
    cout << "Input file opening failed.\n";
    exit(1); // Ends the program
}
```

fail is a member function, so it is called using the stream name and a dot. Of course, the call to in_stream.fail refers only to a call to open of the form in_stream.open, and not to any call to the function open made with any other stream as the calling object.