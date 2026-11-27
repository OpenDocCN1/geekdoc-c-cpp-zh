Stringing together such computations is tedious. Let's say you have a function that is parsing a web page. You want the HTML page, the body within that page, and the first paragraph within that body. You want to code functions that have signatures that look something like this:

```
paragraph XmlDoc -> XmlDoc
...
body XmlDoc -> XmlDoc
...
html XmlDoc -> XmlDoc
...
```

They will support a function that looks something like this:

```
paragraph body (html doc)
```

The problem is that the paragraph, body, and html functions can fail, so you need to allow a type that may be Nothing. Haskell has such a type, called just. just x can wrap Nothing, or some type, like this:

```
Prelude> Just "some string"
Just "some string"
Prelude> Just Nothing
Just Nothing
```

You can strip off the Just with pattern matching. So, getting back to our example, the paragraph, body, and html documents can return Just XmlDoc. Then, you could use the Haskell case statement (which works like the Erlang case statement) and pattern matching to give you something like this:

```
case (html doc) of
    Nothing -> Nothing
    Just x -> case body x of
        Nothing -> Nothing
        Just y -> case paragraph y of
            Nothing -> Nothing
            Just z -> Just z
```

And that result is deeply unsatisfying, considering we wanted to code paragraph 2 body (html doc). What we really need is the Maybe monad. Here's the definition:

```
data Maybe a = Nothing | Just a

instance Monad Maybe where
    return x = Just x
    Nothing >>= f = Nothing
    (Just x) >>= f = f x
...
```

The type we're wrapping is a type constructor that is Maybe a. That type can wrap Nothing or Just a.