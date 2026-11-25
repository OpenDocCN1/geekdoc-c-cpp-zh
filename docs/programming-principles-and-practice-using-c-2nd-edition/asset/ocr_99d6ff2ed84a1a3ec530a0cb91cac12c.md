which, after putting it into a raw string literal, is

```
R"([\w]+{ \d+}( \d+)( \d+)$)"
```

Now all we have to do is to use those patterns. First we will just validate the table layout:

```
int main()
{
    ifstream in("table.txt"); // input file
    if (!in) error("no input file\n");

    string line; // input buffer
    int lineno = 0;

    regex header (R"([\w ]+{ [\w ]+)$)"); // header line
    regex row (R"([\w ]+{ ( \d+)( \d+)( \d+)$)"); // data line

    if (getline(in,line)) { // check header line
        smatch matches;
        if (regex_match(line, matches, header))
            error("no header");
    }
    while (getline(in,line)) { // check data line
        ++lineno;
        smatch matches;
        if (regex_match(line, matches, row))
            error("bad line",to_string(lineno));
    }
}
```

For brevity, we left out the #includes. We are checking all the characters on each line, so we use regex_match() rather than regex_search(). The difference between those two is exactly that regex_match() must match every character of its input to succeed, whereas regex_search() looks at the input trying to find a substring that matches. Mistakenly typing regex_match() when you meant regex_search() (or vice versa) can be a most frustrating bug to find. However, both of those functions use their "matches" argument identically.

We can now proceed to verify the data in that table. We keep a sum of the number of pupils in the boys ("drenge") and girls ("piger") columns. For each row, we check that last field ("ELEVER IALT") really is the sum of the first two