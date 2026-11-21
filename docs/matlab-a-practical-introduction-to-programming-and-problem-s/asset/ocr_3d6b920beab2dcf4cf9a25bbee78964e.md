the execution by printing the word “this.” This continues; the versions of the function are finished in the reverse order, so the program ends up printing the words from the sentence in the reverse order.

# SUMMARY

# Common Pitfalls

+   - Trying to pass just the name of a function to a function function; instead, the function handle must be passed
+   - Thinking that nargin is the number of elements in varargin (it may be, but not necessarily; nargin is the total number of input arguments)
+   - Forgetting the base case for a recursive function

# Programming Style Guidelines

+   - Use anonymous functions whenever the function body consists of just a simple expression.
+   - Store related anonymous functions together in one MAT-file.
+   - If some inputs and/or outputs will always be passed to/from a function, use standard input arguments/output arguments for them. Use varargin and varargout only when it is not known ahead of time whether other input/output arguments will be needed.
+   - Use iteration instead of recursion when possible.

| MATLAB Reserved Words |
| :--- |
| end (for functions) |

| MATLAB Functions and Commands |
| :--- |
| func2str | varargin |
| str2func | varargout |
| fplot | nargin |
| feval | nargout |

| MATLAB Operator |
| :--- |
| handle of anonymous functions @ |

# Exercises

1. An approximation for a factorial can be found using Stirling’s formula:

$n! \approx \sqrt{2 \pi n} (\frac{n}{e})^n$

Write an anonymous function to implement this.