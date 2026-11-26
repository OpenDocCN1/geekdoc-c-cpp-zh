```
/* In a.c */
#include "bashline.h"
void f(const char *s, int i) {
    bash_groupname_completion_function(s, i); /* UB 41 */
}
/* In b.c */
int bash_groupname_completion_funct; /* UB 15, UB 31 */
```

NOTE: The identifier bash_groupname_completion_function referenced here was taken from GNU Bash, version 3.2.

# ## 3.7.10 Compliant Solution (Excessively Long Identifiers)

In this compliant solution, the length of the identifier declaring the function pointer
bash_groupname_completion() in bashline.h is less than 32 characters. Consequently, it
cannot clash with bash_groupname_completion_funct on any compliant platform.

```
/* In bashline.h */
extern char * bash_groupname_completion(const char *, int);
/* In a.c */
#include "bashline.h"
void f(const char *s, int i) {
    bash_groupname_completion(s, i);
}
/* In b.c */
int bash_groupname_completion_funct;
```

# ## 3.7.11 Risk Assessment

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| DCL40-C | Low | Unlikely | Medium | P2 | L3 |

# ## 3.7.12 Related Guidelines

| ISO/IEC TS 17961 | Declaring the same function or object in incompatible ways [funcedcl] |
| :--- | :--- |
| MISRA C:2012 | Rule 8.4 (required) |