Tables 5-1 and 5-2 show examples of tables derived from these entity classes. The names of identifying columns are highlighted. In Table 5-2, the reference to for Party Identifier matches the Value of Party Identifiers Name shown in Table 5-1. Note that including the Identifier Value to the unique identifier allows for George Smith to have two values for “Employee Number” at two different times. Without that, George Smith could not be employed more than once.

Table 5-1: Party Identifiers

| Name <<ID>> | Description | Managed by |
|---|---|---|
| Social Security Number | Number used to identify individual people who are present or future pensioners. | U.S. Social Security Administration |
| Employer Identification Number | Number used to identify corporations. | U.S. Social Security Administration |
| Emp No | Number used to identify individual employees | a specified Company |
| ... | | |

Table 5-2: Party Identifier Values

| <<ID>> assigned to Party | <<ID>> for Party Identifier | <<ID>> Identifier Value | issued by Party | Effective Date | Until Date |
|---|---|---|---|---|---|
| Marlon Brando | Social Security Number | 234-99-3122 | Social Security Administration | February 4, 1940 | July 1, 2004 |
| The Company Company | Employee Identification Number | 99-1234567 | Social Security Administration | August 4, 1989 | -- |
| George Smith | Employee Number | 241533 | Lockheed Martin | December 15, 2004 | December 16, 2004 |
| George Smith | Employee Number | 242687 | Lockheed Martin | January 24, 2006 | August 15, 2009 |