![](bbox=[0.1, 0.1, 0.75, 0.53])

**FIGURE 15.4** Subplot to show temperatures with curves of degrees 1, 2, and 3

be derived here; the derivations can be found in the MATLAB help browser by doing a search for “least squares.”

Least squares regression is implemented in the following in a function mylinfit that receives two vectors x and y, and returns the values of m and b. This is the same algorithm used by the polyfit function for a degree 1 polynomial, so it returns the same values.

```
mylinfit.m

function [m,b] = mylinfit(x,y)
% mylinfit implements a least squares regression for a
% straight line of the form y = mx+b
% Format: mylinfit (x,y)

n = length(x); % Assume y has same length
numerator = n * sum(x .* y) - sum(x) * sum(y);
denom = n * sum(x .^ 2) - (sum(x)) ^ 2;
m = numerator/denom;

b = mean(y) - m*mean(x);
end
```