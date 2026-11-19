# FILE *tmpfile (void)

Creates a temporary file of mode "wb+" that will automatically be removed when closed or when program terminates.

# int fprintf (FILE *stream, char *format, ...)

Converts and writes output to stream under the control of format. Its return value is the number of characters written or negative if an error occurred.

# int printf (char *format, ...)

Equivalent to fprintf (stdout, ...).

# int sprintf (char *s, char *format, ...)

Same as printf except the output is written to the string s.

# int fscanf (FILE *stream, char *format, ...)

Converts and reads data from stream under the control of format. It returns the number of items read or EOF on end of file or error.

# int scanf (char *format, ...)

Equivalent to fscanf (stdin, ...).

# int sscanf (char *s, char *format, ...)

Same as scanf () except the input is read from the string s.

# int fgetc (FILE *stream)

Returns the next character of stream as an integer, or EOF if end of file or error occurred.

# char *fgets (char *s, int n, FILE *stream)

Reads at most the next n-1 characters into the string s, stopping if newline is encountered. It returns s or NULL if end of file or error occurs.

# int fputc (int c, FILE *stream)

Write the character c (converted to unsigned char) on stream. It returns the character written or EOF if error occurred.

# int fputs (char *s, FILE *stream)

Write the string s (follow with \n). It returns nonnegative or EOF for an error.

# int getchar (void)

Equivalent to fgetc (stdin).

# char *gets (char *s)

Reads the next input line into the string s and replaces the terminating \n with \0. It returns s or NULL if end of file or error occurs.