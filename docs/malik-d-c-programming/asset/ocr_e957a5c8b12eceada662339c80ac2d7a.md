```
bool graphType::isEmpty() const
{
   return (gSize == 0);
}
```

The definition of the function createGraph depends on how the data is input into the program. For illustration purposes, we assume that the data to the program is input from a file. The user is prompted for the input file. The data in the file appears in the following form:

```
5
0 2 4 ... -999
1 3 6 8 ... -999
...
```

The first line of input specifies the number of vertices in the graph. The first entry in the remaining lines specifies the vertex, and all of the remaining entries in the line (except the last) specify the vertices that are adjacent to the vertex. Each line ends with the number -999.

Using these conventions, the definition of the function createGraph is:

```
void graphType::createGraph()
{
   ifstream infile;
   char fileName[50];

   int index;
   int vertex;
   int adjacentVertex;

   if (gSize != 0) //if the graph is not empty, make it empty
      clearGraph();

   cout << "Enter input file name: ";
   cin >> fileName;
   cout << endl;

   infile.open(fileName);

   if (!infile)
   {
      cout << "Cannot open input file." << endl;
      return;
   }

   infile >> gSize; //get the number of vertices

   for (index = 0; index < gSize; index++)
   {
      infile >> vertex;
      infile >> adjacentVertex;
   }
```