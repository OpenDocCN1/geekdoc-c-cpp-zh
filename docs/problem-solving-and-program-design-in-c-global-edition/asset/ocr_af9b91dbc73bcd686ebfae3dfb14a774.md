2. Write a C program that scans data to fill the variable college declared below and then displays the contents of the structure with suitable labels.

```
```c
#define STR_LENGTH 50
typedef struct {
    char college_name[STR_LENGTH],
           student_name[STR_LENGTH],
           country[STR_LENGTH];
    int code;
} university_t;
...
university_t college;
```
```

3. How would you call a function scan_university passing college as an output argument?

4. Identify and correct the errors in the following program:

```
```c
typedef struct
{
    char name[15],
         start_date[15],
         double hrs_worked,
summer_help_t;
/* prototype for function scan_sum_hlp goes here */
int
main(void)
{
    struct operator;
    scan_sum_hlp(operator);
    printf("%s\nStarting date: %s\nHours worked:
           %.2f\n", operator);
    return(0);
}
```
```

5. Define a data structure to store the following employee data: salary, department, address (consisting of street address, city, state, zip), and work schedule (consisting of one week's work reports, each of which has description, time, and days components). Define whatever data types are needed.