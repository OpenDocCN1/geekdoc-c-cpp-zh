# Example 4

gmtime converts the calendar time into a broken-down time expressed as Co-ordinated Universal Timer (UTC).

The header <time.h> declares types and functions for manipulating date and time.

+   int tm_hour: hours since midnight
+   int tm_mday: day of the month
+   int tm_mon: months since January
+   int tm_year: years since 1900
+   int tm_wday: days since Sunday
+   int tm_yday: days since January 1

clock_t clock(void)

Clock returns the processor time used by the program since the beginning of execution.

time_t time (time_t *tp)

Time returns the current calendar time or –1 if the time is not available.

double difftime (time_t time2, time_t time1)

difftime returns time2 – time1 expressed in seconds.

# 7. Input / Output <stdio.h>

Following are defined

+   BUFSIZ, EOF, FILE, NULL, size_t, stderr, stdin, stdout

int fflush (FILE *stream)

On an output stream, fflush causes any buffered but unwritten data to be written: fflush(NULL) flushes all output streams.

int fclose(FILE *stream)

flushes any unwritten data for stream, discards any unread buffered input, frees any automatically allocated buffer, then closes the stream.

int remove (const char *filename)

Removes the named file1. It returns non-zero if the attempt fails.

int rename (const char *oldname, const char *newname)

changes the name of a file; it returns non-zero if the attempt fails.

int feof (FILE *stream)

Tests the end of file indicator for the file. Returns non-zero if and only if end of file indicator is set for stream.