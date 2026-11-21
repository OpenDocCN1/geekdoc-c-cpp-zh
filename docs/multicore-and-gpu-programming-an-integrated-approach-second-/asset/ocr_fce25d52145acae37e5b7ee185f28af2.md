# OpenCL helper functions

OpenCL uses a long procedure for setting up the interaction between host and device. This sequence of elementary steps has to be repeated for every OpenCL program is a burden on the programmer. In this section we describe in detail a number of simple functions that are designed to reduce the programmer effort. All the functions are provided as part of the cl_utility.h file.

# F.1 Function readCLFromFile

OpenCL device code is typically compiled on-line. While having the device code as a static string presents no problems, keeping it in a separate file allows the use of the sophisticated programming editors we have all become accustomed to for writing this code. The readCLFromFile function shown below reads the device code from a file and returns it as a C string to the caller for subsequent compilation.

Listing F.1: OpenCL helper function readCLFromFile.

```
// Reads device code from a file and returns a pointer to the buffer ←
holding it
char * readCLFromFile(
	const char* file) // File name holding the device source ←
{
	FILE *f=fopen(file,"rt");
	if(f==NULL)
	{
		printf("Failed to open file %s for reading\n", file);
		return NULL;
	}
	fseek(f, 0, SEEK_END);
	long fsize = ftell(f);
	fseek(f, 0, SEEK_SET);
	char *buffer = (char*)malloc(sizeof(char)*(fsize+1));
	if(buffer==NULL)
	{
		printf("Failed to allocate memory for reading file %s\n", file←
		);

```