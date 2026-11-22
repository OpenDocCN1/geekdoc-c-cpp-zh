```
print "\n";
)
```

The entry-formatting function produces the document content.We take a very simple approach, printing each entry as a series of lines, with a label on each line. If the information corresponding to a particular output line is missing, the line is omitted. For example, the "Email:" line need not be printed for members that have no email address. Some lines, such as the "Address:" line, are composed from the information in multiple columns (street, city, state, zip), so the script must be able to deal with various combinations of missing values. Here's a sample of the output format we'll use:

```
Name: Mike Artel
Address: 4264 Lovering Rd., Miami, FL 12777
Telephone: 075-961-0712
Email: mike_artel@venus.org
Interests: Civil Rights,Education,Revolutionary War
```

For that entry, the RTF representation looks like this:

```
\b Name: Mike Artel\b0 \par
Address: 4264 Lovering Rd., Miami, FL 12777\par
Telephone: 075-961-0712\par
Email: mike_artel@venus.org\par
Interests: Civil Rights,Education,Revolutionary War\par
```

To make the "Name:" line bold, it should begin with \b followed by a space to turn boldface on, and end with \b0 to turn boldface off. The member name is formatted by the format_name() function shown earlier in Section 8.3.1.1,"Generating the Plain Text Member List." Each line has a paragraph marker (\par) at the end to tell the word processor to move to the next line—nothing too complicated. The primary difficulty lies in formatting the address string and determining which output lines to print:

```
sub rtf_format_entry {
(
my $Entry_ref = shift;
print f "\\b Name: \\b0\\par\n", format_name ($Entry_ref);
my $Address = "";
$Address .= " if defined ($Entry_ref->{street});
$Address .= " . $Entry_ref->{city};
$Address .= " if defined ($Entry_ref->{city});
$Address .= " . $Entry_ref->{state};
$Address .= " if defined ($Entry_ref->{state});
Address . = " . $Entry_ref->{zip};
$Address .= " if defined ($Entry_ref->{zip});
print "Address: $Address\\par\n"
if $Address ne "";
print "Telephone: $Entry_ref->{phone}\\par\n"
```