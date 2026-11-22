short, possibly even an access method that simply sets or returns some private field. In such a case, it makes a lot of sense to copy the actual code to the call location, avoiding the stack frame setup and everything else. By removing this overhead, your program will run faster, particularly when the call takes place in a tight loop executed thousands of times.

For some very small functions, the resulting code might even be smaller, as the code pasted in place might be smaller than the code required for the function call. However, notice that if a longer function is inlined and this function is called in many different places in your program, you might experience function code bloat, which is an unnecessary increase in the size of the executable file.

In Object Pascal you can ask the compiler to inline a function (or a method) with the `inline` directive, placed after the function (or method) declaration. It is not necessary to repeat this directive in the definition. Always keep in mind that the `inline` directive is only a hint to the compiler, which can decide that the function is not a good candidate for inlining and skip your request (without warning you in any way). The compiler might also inline some, but not necessarily all, of the calls to the function after analyzing the calling code and depending on the status of the `$INLINE` directive at the calling location. This directive can assume three different values (notice that this feature is independent from the optimization compiler switch):

+   - With `{$INLINE OFF}` you can suppress inlining in a program, in a portion of a program, or for a specific call site, regardless of the presence of the `inline` directive in the functions being called.
+   - With default value, `{$INLINE ON}`, inlining is enabled for functions marked by the `inline` directive.
+   - With `{$INLINE AUTO}` the compiler will generally inline the functions you mark with the directive, plus automatically inline very short functions. Watch out because this directive can cause code bloat.

There are many functions in the Object Pascal Run-Time Library that have been marked as inline candidates. For example, the Max function of the System.Math unit has definitions like:

```
function Max(const A, B: Integer): Integer;
overload; inline;
```

To test the actual effect of inlining this function, I've written the following loop in the InliningTest application project:

```
var
  sw: TStopwatch;
  I, J: Integer;
begin
  J := 0;
  sw := TStopwatch.StartNew;
```