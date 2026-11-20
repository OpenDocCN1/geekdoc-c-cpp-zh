![](bbox=[0.22, 0.09, 0.78, 0.38])

In the file.txt, we get many weird characters before we start to see letters and numbers. Aside from unusual characters, it's important to know how the try-catch-finally process works for using network connections.

When setting up a connection through hypertext transfer protocol (HTTP) to get an image from the internet or models from a web server, we'll want to make sure that the connection didn't disconnect halfway through. Possibly a user name and password was incorrect. All of these situations will need to be caught before we reach a finally{} block and pretend that everything went as expected.

After the file.txt was written, you can get properties on the file and change it to read only. This will throw the exception and you'll get the following error:

```
Access to the path "C:\file.txt" is denied.
UnityEngine. Debug.LogWarning(Object)
Warnings:Start () (at Assets/Warnings.cs:26)
```

This means that the try{} block failed and the catch{} block was activated. When the finally{} block is reached, the file is null and doesn't need to be closed.

There are many different types of exceptions that Unity 3D will often be throwing. It's likely that you might need to move an object and want to catch if a number gets out of hand or you suspect a divide by zero exception might be thrown. These situations are easier to work with if you use try{} and catch{}.

# 7.13 IEnumerator

C# has several built-in interfaces. IEnumerator is just one of them. We used the IComparer interface to sort through distances to gameObjects. The utility of an interface is a means to reduce work. Any task coming up more than a few times should lead toward simplification of work.

An enumerator is a system that is used to iterate through an array. The prefixed letter is an I, so it's an interface, but what does that even mean? An IEnumerator is something that we use on an array of an object with an enumerator interface.

The problem begins as a long list of items. The usual for(int i = 0; i < arrayLength; i++) works fine for most situations, and in fact you can get by with just that. There are cases in which such data is not presented as an array but as an IEnumerator. Extended markup language, which looks a lot like a web page for data, doesn't always present its data to you in the form of an array. We'll find out more about that in a later chapter about reading and writing data.