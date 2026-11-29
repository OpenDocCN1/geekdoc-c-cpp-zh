# 11.3 Catching Errors at Runtime

While you might make valiant efforts to avoid errors during the static analysis phase, it's inevitable that errors will sneak into your live code. Technically speaking, runtime errors occur during the dynamic evaluation phase. These kinds of errors happen for many reasons. You might call a web service and find that the service is down. Your function call will return an empty sequence (or perhaps some kind of error page), which could in turn blow up the next function in your code. If you do not take steps to handle errors during the dynamic evaluation phase, your program will stop running and report an error to your users. This, obviously, is highly undesirable. If you have a hard time deciphering XQuery errors, imagine how your users will feel. Fortunately, there are ways to protect against runtime errors. We'll explore them in this subsection.

Let's begin by introducing a function that will help us simulate dynamic errors: fn:error(). As the name suggests, this function allows us to raise an error in our code. Shall we put this function into a user-defined function and see what happens when we call it? Let's pretend that we're writing a function to fetch data from a website:

```
xquery version "3.1";
```

```
declare function local:fetch-data($URI as xs:string)
as document-node()
{
 fn:error()
};
```

```
local:fetch-data(
 "https://archive.org/metadata/heirofredclyffe00yong"
)
```

This expression purports to call a web service at the Internet Archive to retrieve metadata about a volume we worked with earlier, Charlotte M. Yonge's The Heir of Redclyffe. Instead, the function simply throws an error. What happens when you run this code depends a little on your XQuery