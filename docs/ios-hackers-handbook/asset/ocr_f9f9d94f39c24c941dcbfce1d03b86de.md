Like `sandbox_init`, the other two functions used for initialization take the same three parameters. They also take a fourth parameter that points to an array of strings. `init_sandbox_with_parameters` is used to pass a list of parameters to the Scheme interpreter when evaluating the SBPI script. This feature is useful in a similar manner as the C preprocessor. All parameters must be specified at initialization time.

The extensions passed into the final initialization function, via `init_sandbox_with_extensions`, are quite different from the parameters mentioned previously. Extensions are commonly base paths or may be dynamically added to a process. Unlike parameters, the extension logic is built into the kernel enforcement; each process maintains a list of extension strings currently held and the sandbox consults this list when certain SBPI filters are encountered in the profile rules. `init_sandbox_with_extensions` is used to specify a list of extensions needed by the process immediately.

You use a two-step procedure to dynamically add an extension to a process. First, you issue an extension by calling `sandbox_issue_extension` with the path to add and a pointer to hold an output token. This token is then consumed using `sandbox_consume_extension` to install this extension in a process. The issuing process need not be the same as the consuming process. A parent process that is communicating with a sandboxed child may issue extensions to the child based on an internal policy, for example. The SBPI provides a way to restrict the `sandbox_issue_extension` operation. Without this restriction, a sandboxed child process would be able to issue itself any extension it wanted, rendering this feature useless.

Take a look at another example to illustrate the use of extensions:

```
```c
#include <stdio.h>
#include <sandbox.h>

int main(int argc, char *argv[]) {
    int rv;
    char sb[] =
        "(version 1)\n"
        "(allow default)\n"
        "(deny file-issue-extension)\n"
        "(deny file-read-data)\n"
        " (regex #"^/private/var/tmp/container/*")\n"
        "(allow file-read-data\n"
        "    (require-all)\n"
        "    (extension\n"
        "        (regex #"^/private/var/tmp/container/*")\n"
        "        \"([0-9]+)/.*\"))\n";
    char *errbuff;
    char *token;
    token = NULL;
    rv = sandbox_issue_extension(
```
```