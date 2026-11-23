```
match buildUri stringUri with
| Uri(s) -> downloadPromUri s
| Malformed(s) -> MalformedUri(s)
```

Code snippet DownloadWithWebClient.fs

Finally, consume and appropriately handle your expected return states.

![](bbox=[0.1, 0.25, 0.15, 0.3])

```
let printWebClientOutput clientOutput =
match clientOutput with
| MalformedUri(uri) -> printfn "Input Uri was malformed: %s" uri
| TextContent(content) -> printfn "Page Content: %s" content
| BinaryContent(content) -> printfn "Binary Data: %d" content.Length
| NoContent -> printfn "No content was found."
| WebClientException(s) -> printfn "Exception: %s" (s.ToString())
```

Code snippet DownloadWithWebClient.fs

The F# compiler issue warnings when not all returned states are handled. This provides a much safer style of data handling than exceptions that are in no way encoded in the function signature. Also, as match statements support wildcards, you need to consider only the relevant states to your current context.

![](bbox=[0.1, 0.5, 0.15, 0.55])

```
open System.IO
let downloadToFile (inputUri: WebClientInput) outputLocation =
match downloadWithWebClient inputUri with
| TextContent(text) -> File.WriteAllText( outputLocation, text )
| BinaryContent(binary) -> File.WriteAllBytes( outputLocation, binary )
| _ -> printfn "Download Failed."
```

Code snippet DownloadToFile.fs

It is important to keep in mind that when using wildcards you will no longer receive compiler warnings when some states are not covered in your match statement. For this reason, it is usually best to explicitly match all states in production code. This ensures that potentially relevant states will not be missed with future code changes.

In this example, all your possible inputs and outputs are discretely defined. The beauty in this is that you can now handle these cases in an explicit and elegant way. If you wanted to add an additional input type, you would need only extend WebClientInput and add another case to your match statement. Similarly, if you wanted to add another output case, you simply extend WebClientOutput and add this case as a new return value of your function. This makes it simple to add new input types and output states as the need arises.

# ## Recursively Defined Data Types

Beyond their use in increasing type safety, discriminated unions may also be used to define complex data structures through recursive type definitions. Recursive type definitions are discriminated