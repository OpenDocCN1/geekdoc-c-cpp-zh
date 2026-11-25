```
catch (exception& e) {
    cerr << e.what() << "\n";  // write error message
    clean_up_mess();
}
}
```

We simply made the while-loop's block into a try-block that writes an error message and cleans up the mess. Once that's done, we carry on as always.

What would "clean up the mess" entail? Basically, getting ready to compute again after an error has been handled means making sure that all our data is in a good and predictable state. In the calculator, the only data we keep outside an individual function is the Token_stream. So what we need to do is to ensure that we don't have tokens related to the aborted calculation sitting around to confuse the next calculation. For example,

1+2+3; 4+5;

will cause an error, and 2:3; 4+5 will be left in the Token_stream's and cin's buffers after the second + has triggered an exception. We have two choices:

+   [1] Purge all tokens from the Token_stream.
+   [2] Purge all tokens from the current calculation from the Token_stream.

The first choice discards all (including 4+5), whereas the second choice just discards 2:3;, leaving 4+5 to be evaluated. Either could be a reasonable choice, and either could surprise a user. As it happens, both are about equally simple to implement. We chose the second alternative because it simplifies testing.

So we need to read input until we find a semicolon. This seems simple. We have get() to do our reading for us so we can write a clean_up_mess() like this:

```
void clean_up_mess() {    // naive
{
    while (true) {        // skip until we find a print
        Token t = ts.get();
        if (t.kind == print) return;
    }
}
}
```

Unfortunately, that doesn't work all that well. Why not? Consider this input:

1@z; 1+3;

The @ gets us into the catch-clause for the while-loop. Then, we call clean_up_mess() to find the next semicolon. Then, clean_up_mess() calls get() and reads the z. That gives another error (because z is not a token) and we find ourselves in main()'s catch(..) handler, and the program exits. Oops! We don't get a chance to evaluate 1+3. Back to the drawing board!

We could try more elaborate trys and catches, but basically we are heading into an even bigger mess. Many try-blocks is a sign of poor design; we have better techniques (§18.4.1, §18.4.2). Errors are hard to handle, and errors during error handling are even worse than other errors. So, let's try to devise some way to flush characters out of a Token_stream that couldn't possibly throw an exception. The only way of getting input into our calculator is get(), and that can – as we just