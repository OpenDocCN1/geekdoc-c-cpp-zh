# Why You Should Avoid 'goto'

There is probably no programming concept that will evoke such an extreme negative reaction as using goto. But what makes it so bad?

The answer is that goto is that it has a profoundly negative effect on code readability and maintainability.

The earlier code sample is probably goto at its best. Here's an example of goto at its worst:

```
public void FindNeedleInHaystack(int[,] haystack, int needle)
{
    int x = 0;

    Top:
    int y = 0;

    TryAgain:
    int z = 0;

    Next:
    if (z >= haystack.GetLength(2))
    {
        y++;
        goto TryAgain;
    }

    if (haystack[x, y, z] == needle) goto Found;

    z++;
    goto Next;

    y++;
    if (y < haystack.GetLength(1)) goto TryAgain;

    x++;

    if (x < haystack.GetLength(0)) goto Top;

    goto End;

    Found:
    Console.WriteLine($"Found at ({x}, {y}, {z}).");

    End:
    ;
}
```

Pop Quiz: Does this code have the same functionality as before?

It is supposed to. I just unrolled the loops into goto statements, but in theory, kept the same functionality. But I'm having a hard time verifying that it still produces the correct results. And I wrote the thing!

The massive drop in readability is also a maintainability killer. Once a goto has been added, it tends to become impossible to extract. It's like a tack or a leech. One does not simply remove it.

Furthermore, gotos are contagious. One goto begets more gotos. In the original goto code, the mostly reasonable goto Found; produced a second less reasonable goto End; This is commonplace with gotos.

The above code is an especially bad example, but once goto pops up, it morphs into this pretty quickly.

The reality is, by applying refactorings like extracting pieces into methods and just reorganizing confusing code, you can always rewrite goto code in a way that doesn't require goto. And nearly every experienced developer will tell you that taking this approach will save you a lot of pain in the long term.