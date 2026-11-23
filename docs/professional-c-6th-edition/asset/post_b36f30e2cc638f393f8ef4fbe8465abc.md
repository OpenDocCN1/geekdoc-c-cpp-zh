
ArticleCitations(const ArticleCitations& src);
ArticleCitations& operator=(const ArticleCitations& rhs);

const std::string& getArticle() const;
int getNumCitations() const;
const std::string& getCitation(int i) const;

private:
void readFile(const std::string& filename);
void copy(const ArticleCitations& src);

std::string m_article;
std::string* m_citations { nullptr };
int m_numCitations { 0 };
};

The implementation is as follows. Keep in mind that this program is buggy! Don't use it verbatim or as a model.

```
ArticleCitations::ArticleCitations(const std::string& filename)
{
    // All we have to do is read the file.
    readFile(filename);
}
```

```
ArticleCitations::ArticleCitations(const ArticleCitations& src)
{
    copy(src);
}
```

```
ArticleCitations& ArticleCitations::operator=(const ArticleCitations& rhs)
{
    // Check for self-assignment.
    if (this == &rhs) {
        return *this;
    }
    // Free the old memory.
    delete [] m_citations;
    // Copy the data.
    copy(rhs);
    return *this;
}
```

```
void ArticleCitations::copy(const ArticleCitations& src)
{
    // Copy the article name, author, etc.
    // m_article = src.m_article;
    // Copy the number of citations.
    m_numCitations = src.m_numCitations;
    // Allocate an array of the correct size.
    m_citations = new std::string[m_numCitations];
    // Copy each element of the array.
    for (int i { 0 }; i < m_numCitations; ++i) {
        m_citations[i] = src.m_citations[i];
    }
}
```

```
```cpp
ArticleCitations::ArticleCitations()
{
    delete [] m_citations;
}

void ArticleCitations::readFile(const std::string& filename)
{
    // Open the file and check for failure.
    std::ifstream inputFile( filename );
    if (inputFile.fail())
        throw std::invalid_argument( "Unable to open file" );
    }
    // Read the article author, title, etc. line.
    getline(inputFile, m_article);

    // Skip the whitespace before the citations start.
    inputFile >> ws;

    int count = 0;
    // Save the current position so we can return to it.
    streampos citationsStart = inputFile.tellg();
    // First count the number of citations.
    while (!inputFile.eof() )
    {
        // Skip whitespace before the next entry.
        inputFile >> ws;
        string temp;
        getline(inputFile, temp);
        if (!temp.empty())
        {
            ++count;
        }
    }

    if (count != 0) {
        // Allocate an array of strings to store the citations.
        m_citations = new string[count];
        m_numCitations = count;
        // Seek to the start of the citations.
        inputFile.seekg(citationsStart);
        // Read each citation and store it in the new array.
        for (count = 0; count < m_numCitations; ++count) {
            getline(inputFile, temp);
            if (!temp.empty())
                m_citations[count] = temp;
        }
    } else {
        m_numCitations = -1;
    }
}

const string& ArticleCitations::getArticle() const { return m_article; }
int ArticleCitations::getNumCitations() const { return m_numCitations; }
const string& ArticleCitations::getCitation(int i) const { return m_citations[i]; }
```
```

## Testing the ArticleCitations Class

The following program asks the user for a filename, constructs an ArticleCitations instance for that file, and passes this instance by value to the processCitations() function, which prints out all the information. Passing the instance by value to the function is done for this buggy example. In production code, you should pass by reference-to-const.

```
void processCitations(ArticleCitations cit)
{
    println("{}", cit.getArticle());
    for (int i = 0; i < cit.getNumCitations(); ++i) {
        println("{}", cit.getCitation(i));
    }
}

int main()
{
    while (true) {
        print("Enter a file name (\"STOP\" to stop): ");
        string filename;
        cin >> filename;
        if (filename == "STOP") { break; }
        ArticleCitations cit { filename };
        processCitations(cit);
    }
}
```

You decide to test the program on the Alan Turing example (stored in a file called paper1.txt). Here is the output:

```
Enter a file name ("STOP" to stop): paper1.txt
Alan Turing, "On Computable Numbers, with an Application to the
Entscheidungsproblem", Proceedings of the London Mathematical Society, Series 2,
Vol. 42 (1936-37), 230-265.

[ 4 empty lines omitted for brevity ]

Enter a file name ("STOP" to stop): STOP
```

That doesn't look right. There are supposed to be four citations printed instead of four blank lines.

# Message-Based Debugging

For this bug, you decide to try log-based debugging, and because this is a console application, you decide to just print messages using println(). In this case, it makes sense to start by looking at the function that reads the citations from the file. If that doesn't work right, then obviously the object won't have the citations. You can modify readFile() as follows:

```
void ArticleCitations::readFile(const string& filename)
{
    // Code omitted for brevity.

    // First count the number of citations.
    println("readFile(): counting number of citations");
    while (!inputFile.eof()) {
        // Skip whitespace before the next entry.
```

```
inputFile >> ws;
string temp;
getline(inputFile, temp);
if (!temp.empty()) {
    println("*Citation {}: {}", count, temp);
    ++count;
}
```

```
println("*Found {} citations*", count);
println("readFile(): reading citations");
if (count != 0) {
    // Allocate an array of strings to store the citations.
    m_citations = new string[count];
    m_numCitations = count;
    // Seek back to the start of the citations.
    inputFile.seekg(citationsStart);
    // Read each citation and store it in the new array.
    for (count = 0; count < m_numCitations; ++count) {
        string temp;
        getline(inputFile, temp);
        if (!temp.empty()) {
            println("{}", temp);
            m_citations[count] = temp;
        }
    }
} else {
    m_numCitations = -1;
}
println("readFile(): finished");
}
```

Running the same test with this program gives the following output:

```
Enter a file name ("STOP" to stop): paper1.txt
readFile(): counting number of citations
Citation 0: Gödel, "Über formal unentscheidbare Sätze der Principia Mathematica und verwandter Systeme, I". Monatshefte Math. Phys., 38 (1931), 173-198.
Citation 1: Alonzo Church, "An unsolvable problem of elementary number theory", American J. of Math., 58 (1936), 345-363.
Citation 2: Alan Turing, "On Computable Numbers, with an Application to the Entscheidungsproblem", J. of Symbolic Logic, 1 (1936), 40-41.
Citation 3: B.W. Hobson, "Theory of functions of a real variable (2nd ed., 1921)", 87-88.
Found 4 citations
readFile(): reading citations
readFile(): finished
Alan Turing, "On Computable Numbers, with an Application to the Entscheidungsproblem", Proceedings of the London Mathematical Society, Series 2, Vol. 42 (1936-37), 230-265.
[ 4 empty lines omitted for brevity ]
Enter a file name ("STOP" to stop): STOP
```

As you can see from the output, the first time the program reads the citations from the file, to count them, it reads them correctly. However, the second time, they are not read correctly; nothing is printed between "readFile(): reading citations" and "readFile(): finished" — why not? One way to delve deeper into this issue is to add some debugging code to check the state of the file stream after each attempt to read a citation:

```
```cpp
void printStreamState( const istream& inputStream )
{
    if ( inputStream.good() ) { println( "stream state is good" ); }
    if ( inputStream.bad() ) { println( "stream state is bad" ); }
    if ( inputStream.fail() ) { println( "stream state is fail" ); }
    if ( inputStream.eof() ) { println( "stream state is eof" ); }
}
```
```

```
```cpp
void ArticleCitations::readFile( const string& filename )
{
    // Code omitted for brevity.

    // First count the number of citations.
    println( "readFile(): counting number of citations" );
    while ( !inputFile.eof() ) {
        // Skip whitespace before the next entry.
        inputFile >> ws;
        printStreamState( inputFile );
        string temp;
        getline( inputFile, temp );
        printStreamState( inputFile );
        if ( !temp.empty() ) {
            println( "Citation {}: {}", count, temp );
            ++count;
        }
    }

    println( "Found {} citations", count );
    println( "readFile(): reading citations" );
    if ( count != 0 ) {
        // Allocate an array of strings to store the citations.
        m_citations = new string[ count ];
        m_numCitations = count;

        // Seek back to the start of the citations.
        inputFile.seekg( citationsStart );
        // Read each citation and store it in the new array.
        for ( count = 0; count < m_numCitations; ++count ) {
            string temp;
            getline( inputFile, temp );
            printStreamState( inputFile );
            if ( !temp.empty() ) {
                m_citations[ count ] = temp;
            }
        }
    }
}
```
```
