```
procedure (n: Integer)
begin
  Show (IntToHex (n, 4));
end;
CallTwice (100,
  procedure (n: Integer)
  begin
    Show (FloatToStr(sqrt(n)));
  end,
end;
```

From the syntax point of view notice the procedure passed as parameter within parentheses and not terminated by a semicolon. The actual effect of the code is to call the IntToHex with 48 and 49 and the FloatToStr on the square root of 100 and 101, producing the following output:

```
0030
0031
10
10.0498756211209
```

# Using Local Variables

We could have achieved the same effect using method pointers albeit with a different and less readable syntax. What makes anonymous method clearly different is the way they can refer to local variables of the calling method. Consider the following code:

```
procedure TFormAnonymousFirst.btnLocalValClick(
  Sender: TObject);
var
  aNumber: Integer;
begin
  aNumber := 0;
  CallTwice (10,
    procedure (n: Integer)
    begin
      Inc (aNumber, n);
      Show (IntToStr (aNumber));
    end;
  end;
```

Here the method, still passed to the callTwice procedure, uses the local parameter n, but also a local variable from the context from which it was called, aNumber. What's the effect? The two calls of the anonymous method will modify the local variable, adding the parameter to it, 10 the first time and 11 the second. The final value of aNumber will be 21.