# >| justify.m (Page 1 of 2)

```
> %export justify
> %include "listtools.m"
>
>   -justify -compress -justifytext
>   -justifyline -splittext -splitline
>
> string == [char]
>
> justify :: num -> string -> string
> justify width text = justifytext width (compress text)
```

Warning: it is assumed that each word in the text
is not greater than the specified width

Reduce multiple white space to a single space
and delete all leading and trailing white space

```
> compress :: string -> string
> compress line
>   = (notrailing . xcompress . noleading) line
>   where
>     xcompress [] = []
>     xcompress (front : rest)
>       = ' ' : (xcompress (dropwhile isspace rest)),
>         if isspace front
>       = front : (xcompress rest), otherwise
>     notrailing = reverse . (dropwhile isspace) . reverse
>     noleading = dropwhile isspace
```

Split text and justify a line at a time, it passes
the number of gaps between words and the number of
leftover spaces

```
> justifytext :: num -> string -> string
> justifytext width text
>   = text ++ "\n", if (# text) <= width
>   | last line in paragraph
>   = (justifyline line gaps leftover)
>   ++ (justifytext width restoftext), otherwise
>   where
>     (line, leftover, restoftext) = splittext width text
>     gaps = occurs line ' '
```