```
: @param $name The name of the person to be saluted
: @return An English-language salutation
:
declare function greet:say-hello($name as xs:string?) as
xs:string
{
    "Hello, " || $name || "!"
};
```

Notice that XQDoc comments are still valid XQuery comments. However, they add an additional bit of syntax—a tilde (~)—after the opening smiley face to indicate that what follows should be interpreted as XQDoc comments.

XQDoc allows a mixture of free comments and designators, or tags. The convention is to place free comments at the top of the comment block. In free comments, you should explain the purpose of the module or function you’re describing. The structured designators provide metadata about different aspects of the model or function. In the case of the module above, they indicate the author and version of the code and provide a link to a web page to consult for more information. In the XQDoc comments about the function in the module, we make use of two tags to provide information about the input argument and the return value. As with good commenting practice in general, we do not simply repeat information about names and types from the function signature. Rather, we also explain what these values represent in the context of the program.

The valid tags in XQDoc are @author, @deprecated, @error, @param, @return, @since, @see, and @version. We’ve already seen several of these in practice. The @since tag allows you to indicate the version number since a certain function or feature has been provided. The @deprecated tag, by contrast, indicates that you intend to remove a function or feature after a certain point. Generally, you would deprecate a function, that is, mark it as outdated, when you have provided a better function or feature for your users. You should suggest how to replace the deprecated function, possibly by pointing users to instructions on a website using a @see comment. Finally, the @error tag allows you to specify one or more errors