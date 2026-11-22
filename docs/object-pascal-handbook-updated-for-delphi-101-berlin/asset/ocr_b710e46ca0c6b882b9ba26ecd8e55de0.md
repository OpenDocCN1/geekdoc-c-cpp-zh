As a further example, I've modified the OnBefore code so that in case you are calling Age it returns a given value and skips executing the actual method:

```
vm1.OnBefore := procedure(Instance: TObject; Method: TRttiMethod;
  const Args: TArray<TValue>; out DoInvoke: Boolean;
  out Result: TValue)
begin
  Show ('Before calling ' + Method.Name);
  if Method.Name = 'Age' then
  begin
    Result := 33;
    DoInvoke := False;
  end;
end;
```

The output changes from the version above, as follows (notice that the Age calls and the relative OnAfter events are skipped):

Before calling Age
Age: 33
Before calling ToString
Before calling Age
After calling ToString
After calling Mark
Person: TPerson is 33 years old
Class: TPerson
Base Class: TPerson

Now that we have seen the technical details behind Virtual Methods Interceptor, we can get back to figure out in which scenarios you'd want to use this feature. Again, there is basically no reason to us this in a standard application. The focus, instead, is mostly for those who develop advanced libraries and need to implement a custom behavior for testing or processing objects.

For example, this could help building a unit testing library, although it would be limited to virtual methods only. You'd also possibly use this along with custom attributes to implement a coding style similar to Aspect Oriented Programming.

# RTTI Case Studies

Now that I've covered the foundations of RTTI and the use of attributes it is worth looking into some real world situations in which using these technique will prove useful. There are many scenarios in which a more flexible RTTI and the ability to customize it through attributes is relevant, but I have no room for a long list of situations. What I'll do instead is guide you in the step-by-step development of two simple but significant examples.