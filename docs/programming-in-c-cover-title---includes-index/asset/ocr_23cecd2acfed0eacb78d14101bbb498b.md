```
{
freopen("abc.txt","w",stdout);
printf("Where will this gets printed?");
}
```

The mentioned piece of code on execution prints the string “Where will this gets printed?” to the file abc.txt instead of printing it on the screen because the stream stdout has been redirected.

# 5. What is file handle?

The file descriptor of a stream is also known as the **file handle**. It is a non-negative integer that can completely describe the stream. The file handle (i.e. file descriptor) of a stream can be determined by using the function fileno. The function fileno is defined in the header file stdio.h as:

```
int fileno(FILE * stream);
```

The important points about the function fileno are as follows:

+   1. The fileno is actually a macro defined in the header file stdio.h as: #define fileno(f) (((f)->_file)

+   2. It returns the integer file handle associated with the stream.

The following piece of code illustrates the use of the function fileno to retrieve the file handles of the standard streams stdin and stdout:

```
#include<stdio.h>
#include<io.h>
main()
{
printf("File handle of the standard input stream is %d\n",fileno(stdin));
printf("File handle of the standard output stream is %d\n",fileno(stdout));
}
```

The mentioned code on execution outputs
File handle of the standard input stream is 0
File handle of the standard input stream is 1

# 6. How can I restore a redirected stream?

The following steps should be followed to redirect a stream and restore it back:

+   1. Duplicate the file handle of the stream before redirecting it by using the function dup. The function dup is declared in the header file io.h as int dup(int handle). It takes the handle of the stream as an input for which a duplicate handle is to be created.

+   2. Redirect the stream by using the function freopen.

+   3. Work with the redirected stream and close it after the use by using the function fclose.

+   4. Restore the original stream back by using the function fdopen. The function fdopen opens a stream that has been duplicated with the function dup.

The following piece of code illustrates the redirection and restoration of the standard stream stdout:

```
#include<stdio.h>
#include<io.h>
main()
{
int dup_handle;
dup_handle=dup(fileno(stdout)); //Duplicating the file handle of the stream stdout
printf("Writing to original stdout stream\n");
printf("This will be printed on the screen\n");
freopen("abc.txt","w",stdout); //Redirecting the stream
```