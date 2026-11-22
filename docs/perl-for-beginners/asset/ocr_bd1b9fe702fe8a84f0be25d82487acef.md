In the case of the m/// construction, it is permissible to omit the m; rather than if ($a =~ m/ cat/) it works just as well to write if ($a =~ /cat/). This abbreviation saves so little typing that it seems pointless for the language to include it; however, because one can omit the m, Perl programmers almost always do omit it – so that readers who move on to other Perl textbooks could be confused if the abbreviation were not mentioned here.12

Also with the m/// construction, alongside =~ for “matches” there is also the symbol !~ for “does not match”:

```
$a = "location";
if ($a !~ /dog/)
{
    print "No dog here.\n";
}
```

No dog here.

If the !~ symbol did not exist, it would of course be easy enough to achieve the same by writing:

```
if (not($a =~ /dog/))
```

but perhaps this abbreviation earns its keep a little better than the omission of m.

# 10.2 Character classes

Matching a specific substring gets us only so far in practice. Things get more interesting when our patterns refer to classes of characters, repetitions of pattern elements, and so forth.

To make the discussion concrete, let us suppose that (via the INFILE handle) we are reading the text file shown as Figure 1, which is a list of English counties and their populations (in thousands) at the year 1966. (We could of course have used newer data – but it happens that the 1960s data have features which will be helpful for illustrating certain aspects of Perl.)

Intentionally, I have set the file out rather messily – some lines have whitespace before the county name, and the whitespace within some county names and separating names from population figures varies from line to line, containing spaces, tab characters, or both. Text files in real life often are rather messy, and Perl is good for dealing with that kind of mess: messy input will give the pattern matcher good practice.