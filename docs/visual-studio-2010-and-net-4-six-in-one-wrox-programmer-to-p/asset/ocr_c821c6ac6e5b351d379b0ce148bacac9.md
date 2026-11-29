As written, this code executing on a single thread will spend valuable time waiting for I/O operations to complete (for example, delays in addressing the server that contains the requested resources), whereas it could be instead working toward some CPU operations in the meantime. This may not seem like much. But if you have a multitude of similar calls, the overhead quickly adds up and the amount of “speed” you could gain by making your application more parallel can be very significant.

What you need is the capability to easily create threads, and, within a thread, designate the points of asynchronous execution that allow putting that thread to sleep until the asynchronous call returns, and letting another thread do something more useful in the meantime.

F# asynchronous workflows enable you to do just that. They use the workflow syntax you saw in the preceding sections to manipulate values of the Microsoft.FSharp.Control.Async class. This class provides the representation to model asynchronous computations, and contains various members for constructing and manipulating Async values by hand (in case you need finer control).

With the help of a couple Async members, you can easily rewrite the pseudo-code you saw earlier as follows.

First, create an Async value representing the computation to process a URL. Here you can see a quick-and-dirty implementation that yields a good enough approximation to counting the words in a text file accessed via a URL:

```
open Microsoft.FSharp.Control.WebExtensions

let processUrl1 =
    async {
        let uri = new System.Uri(uri)
        let client = new System.Net.WebClient()
        let! content = client.AsyncDownloadString uri
        let res =
            content.Split([| ' '; '\n'; '\r'; '\t'; '/'; '\\'; '='; '-'; '?'; '*'; ':'; ';'; '.'; ','; '!' |], '*'; '*'; '*' |])
            *> Seq.filter (fun s -> s <> "")
            *> Seq.distinct
            *> Seq.length
        return uri, res
    }
```

The Microsoft.FSharp.Control.WebExtensions module that you opened before defining processUrl1 contains a couple of extension members (or, in F# terminology, type augmentations) that make it easier to create Async values from web-based activities. In particular, it defines AsyncDownloadString, which takes a Uri parameter and returns an asynchronous computation to download its content as a string.

Note that in the previous computation expression AsyncDownloadString is invoked using a let!. Indeed, in async computation expressions, a let! binding is implemented by calling the right-hand side asynchronously (thus, it must be an Async value), and putting the thread to sleep until that computation returns — in essence, giving you a nice syntax sugar to conveniently work with asynchronous computations.