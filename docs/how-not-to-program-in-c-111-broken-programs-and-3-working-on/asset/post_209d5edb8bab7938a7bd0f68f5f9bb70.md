
```cpp
40 // Save our place
41 if (setjmp(top_level) == 0)
42 {
43 first = combine(first,
44 std::string("second "));
45 } else {
46 std::cout <<
47 "Length limit exceeded\n";
48 break;
49 }
50 }
51 return (0);
52 }
```

(Next Hint 146. Answer 66.)

## Program 55: Sheepish Programming

Farmer Brown, a sheep farmer, had a neighbor who could just look at a flock and tell how many sheep there were at a glance. He wondered how his friend could count so fast, so he asked him.

> "Ian, how can you tell how many sheep you have so quickly?"

> "Simple," Ian replied. "I just count the legs and divide by 4."

Farmer Brown was so impressed by this that he wrote a short C++ program to verify the Ian sheep-counting algorithm. It wouldn't work for large herds. Why?

```cpp
/**********************************************************************
 * sheep -- Count sheep by counting the
 *     number of legs and dividing by 4. *
 **********************************************************************/
#include <iostream>
/*
 * The number of legs in some different
 * size herds.
 */
const short int small_herd = 100;
const short int medium_herd = 1000;
const short int large_herd = 10000;
/**********************************************************************
 * report_sheep -- Given the number of legs,
 *     tell us how many sheep we have.
 **********************************************************************/
static void report_sheep(
    const short int legs    // Number of legs
)
{
    std::cout <<
        "The number of sheep is: " <<
        (legs/4) << std::endl;
}
int main() {
    report_sheep(small_herd*4); // Expect 100
    report_sheep(medium_herd*4); // Expect 1000
    report_sheep(large_herd*4); // Expect 10000
    return (0);
}
```

(Next Hint 165. Answer 1.)

## Program 56: The Magic Is Gone from the Program

The following program is designed to see if two files in two directories contain a magic number.

In our test case, we have the files:

```
first/first
second/second
```

Both these files contain the magic number.

What does the program output and why?

```cpp
1 /********************************************************************
2 * scan_dir -- Scan directories for magic files *
3 * and report the results. *
4 * *
5 * Test on the directories "first" and "second". *
6 *********************************************************************/
7 #include <iostream>
8 #include <dirent.h>
9 #include <fcntl.h>
10 #include <unistd.h>
11 const long int MAGIC = 0x464c457f; // Linux executable magic #
12 /********************************************************************
13 * next_file -- find a list of files with magic *
14 * numbers that match the given number. *
15 * *
16 * Returns the name of the file or *
17 * NULL if no more files. *
18 *********************************************************************/
19 char *next_file(
20 DIR *dir // Directory to scan
21 ) {
22 // Current entry in the dir
23 struct dirent *cur_ent;
24
25 while (1) {
26 cur_ent = readdir(dir);
27 if (cur_ent == NULL)
28 return (NULL);
29
30
31	int fd = open(cur_ent->d_name, O_RDONLY);
32	if (fd < 0) {
33		// Can't get the file so try again
34		continue;
35	}
36
37	int magic;		// The file's magic number
38
39	// Size of the header read
40	int read_size =
41	read(fd, &magic, sizeof(magic));
42
43	if (read_size != sizeof(magic)) {
44		close(fd);
45		continue;
46	}
47
48	if (magic == MAGIC) {
49		close(fd);
50		return (cur_ent->d_name);
51	}
52	close(fd);
53	}
54}
55 /********************************************************************
56 * scan_dir -- Scan a directory for the files *
57 * we want. *
58 ********************************************************************/
59 char *scan_dir(
60	const char dir_name[] // Directory name to use
61 ) {
62	// Directory to scan
63	DIR *dir_info = opendir(dir_name);
64	if (dir_info == NULL)
65	return (NULL);
66
67	chdir(dir_name);
68
69	// Name of the file we just found
70	char *name = next_file(dir_info);
71	closedir(dir_info);
72
73	chdir("..");		// Undo the original chdir
74
75	return (name);
76}
77
78 int main() {
79 // Find a file in the directory "first"
80 char *first_ptr = scan_dir("first");
81
82 // Find a file in the directory "second"
83 char *second_ptr = scan_dir("second");
84
85 // Print the information about the dir first
86 if (first_ptr == NULL) {
87 std::cout << "First: NULL ";
88 } else {
89 std::cout << "First: " << first_ptr << " ";
90 }
91 std::cout << '\n';
92
93 // Print the information about the dir second
94 if (second_ptr == NULL) {
95 std::cout << "Second: NULL ";
96 } else {
97 std::cout << "Second: " << second_ptr << " ";
98 }
99 std::cout << '\n';
100 return (0);
101 }
```

(Next Hint 86. Answer 100.)

Real Software Engineers work from 9 to 5, because that is the way the job is described in the formal spec. Working late would feel like using an undocumented external procedure.

## Program 57: How Not to Read a File

What kind of portability problems exist in the following code?

```cpp
1 #include <iostream>
2
3 /*
4  * A data structure consisting of a flag
5  * which indicates which long int parameter
6  * follows.
7  */
8 struct data
9 {
10     // Flag indicating what's to follow
11     char flag;
12
13     // Value of the parameter
14     long int value;
15 };
16
17 /********************************************************************
18  * read_data -- Read data from the given file *
19  ********************************************************************/
20 void read_data(
21     std::istream &in_file, // File to read
22     struct data &what // Data to get
23 )
24 {
25     in_file.read(
26         dynamic_cast<char *>(&what),
27         sizeof(what));
28 }
```

(Next Hint 161. Answer 71.)

One electronic time card program had an interesting way of finishing up:

Timecard entry complete
Press 'Enter' to exit the program.

## Program 58: Weird Names

The subroutine tmp_name is designed to return the name of a temporary file. The idea is to generate a unique name each time it is called: /var/tmp/tmp.0, /var/tmp/tmp.1, /var/tmp/tmp.2, ...

The names that are generated are certainly unique, but not what the programmer intended.

```cpp
1 /********************************************************************
2 * tmp_test -- test out the tmp_name function. *
3 *
4 #include <iostream>
5 #include <cstdio>
6 #include <cstring>
7 #include <sys/param.h>
8 /********************************************************************
9 * tmp_name -- return a temporary file name *
10 *
11 * Each time this function is called, a new *
12 * name will be returned. *
13 *
14 * Returns: Pointer to the new file name. *
15 **********************************************************************/
16 char *tmp_name(void) {
17 // The name we are generating
18 char name[MAXPATHLEN];
19
20 // The base of the generated name
21 const char DIR[] = "/var/tmp/tmp";
22
23 // Sequence number for last digit
24 static int sequence = 0;
25
26 ++sequence; /* Move to the next file name */
27
28 sprintf(name, "%s.%d", DIR, sequence);
29 return (name);
30 }
31
32 int main() {
33 char *a_name = tmp_name(); // A tmp name
34 std::cout << "Name: " << a_name << std::endl;
35 return (0);
36 }
```

(Next Hint 176. Answer 18.)

## Program 59: Son of Weird Names

This program is designed to generate unique names every time tmp_name is called. To test it, we decided to print a couple of names. Yet our test isn't working. Why?

```cpp
1 /**********************************************************************
2 * test the tmp_name function. *
3 ************************************************************************/
4 #include <iostream>
5 #include <cstdio>
6 #include <cstring>
7 #include <sys/param.h>
8 /**********************************************************************
9 * tmp_name -- return a temporary file name. *
10 *
11 * Each time this function is called, a new
12 * name will be returned.
13 *
14 * Returns
15 * Pointer to the new file name.
16 ************************************************************************/
17 char *tmp_name(void)
18 {
19 // The name we are generating
20 static char name[MAXPATHLEN];
21
22 // The directory to put the temporary file in
23 const char DIR[] = "/var/tmp/tmp";
24
25 // Sequence number for last digit
26 static int sequence = 0;
27
28 ++sequence; /* Move to the next file name */
29 std::sprintf(name, "%s.%d", DIR, sequence);
30 return(name);
31 }
32
33
34 int main()
35 {
36 // The first temporary name
37 char *a_name = tmp_name();
38
39 // The second temporary name
```
