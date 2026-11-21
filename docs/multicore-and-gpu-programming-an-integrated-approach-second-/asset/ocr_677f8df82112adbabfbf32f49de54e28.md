+   isRunning(): returns true if the thread is currently running.

+   isFinished(): returns true if the thread has competed execution of the provided function.

+   **How to collect the result of the function:** QFuture is a class template that allows also the retrieval of the function return value. The example that follows illustrates how.

Let us consider an MD5-hash calculating program that is supposed to print out the 16-byte checksum for every file specified as a parameter. The twist in Listing 9.1 is that each MD5 calculation is run concurrently:

Listing 9.1: A program that calculates the MD5 hash for each of the files passed as parameters to it, by invoking a Q-managed thread for handling each file.

```
// File : md5Ex/md5Ex.cpp

#include "md5.h"
#include <QtConcurrentRun>
#include <QFuture>

int main(int argc, char *argv[])
{
    int N = argc - 1;
    QFuture < string > f[N];
    char *buffers[N];
    // scan all the filenames supplied
    for (int i = 0; i < N; i++)
    {
        buffers[i] = 0;
        FILE *fin;
        fin = fopen(argv[i + 1], "r");
        if (fin != 0) // if the file exists
        {
            fseek(fin, 0, SEEK_END);
            int fileSize = ftell(fin); // find out the size
            fseek(fin, 0, SEEK_SET);

            buffers[i] = new char[fileSize + 1]; // allocate enough ->
            memory
            fread(buffers[i], fileSize, 1, fin); // read all of it in ->
            memory
            buffers[i][fileSize + 1] = 0; // terminate by 0 as ->
            md5() expects a string
            fclose(fin);
            string s(buffers[i]);
            f[i] = QtConcurrent::run(md5, move(s)); // calculate ->
            the MD5 hash in another thread
        }
    }
    for (int i = 0; i < N; i++)
```