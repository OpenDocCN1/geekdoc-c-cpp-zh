
## 8.4.6 Historical League Common-Interest Searching

The db_browse.pl and score_browse.pl scripts enable the user to make a selection from a list of choices in an initial page, where the choices are presented as hyperlinks that re-invoke the script with particular parameter values. Another way to enable users to provide information is to present a form that the user fills in. This is more appropriate when the range of possible choices isn't constrained so easily determined set of values. Our next script demonstrates this method of soliciting user input.

In Section 8.3, "Putting DBI to Work," we constructed a command-line script, interests.pl, for finding Historical League members who share a particular interest. However, that script isn't something that League members have access to; the League secretary must run the script from the command prompt and then mail the result to the League member who requested the list. It'd be nice to make this search capability more widely available so that members could use it for themselves. Writing a Web-based script is one way to do that. The rest of this section discusses two approaches to table searching. The first is based on pattern matching, and the second uses MySQL FULLTEXT search capabilities.

### 8.4.6.1 Performing Searches Using Pattern Matching

The first search script, ushl_browse.pl, displays a form into which the user can enter a keyword. When the user submits the form, the script is re-invoked to search the member table for qualifying members and display the results. The search is done by adding the '%' wildcard character to both ends of the keyword and performing a LIKE pattern match, which finds rows that have the keyword anywhere in the interests column value.

The main part of the script displays the keyword form. It also checks to see if a keyword was just submitted and performs a search if so:

```
my $title = "U.S. Historical League Interest Search";
print header();
print start_html(-title => $title, -bgcolor => "white");
print h1($title);
```

```
# parameter to look for
my $keyword = param("keyword");
```

```
# Display a keyword entry form. In addition, if $keyword is defined,
# search for and display a list of members who have that interest.

print start_form(-method => "post");
print p("Enter a keyword to search for:");
print textfield(-name => "keyword", -value => "", -size => 40);
print submit(-name => "button", -value => "Search");
print end_form();
```

```
# connect to server and run a search if a keyword was specified
if (defined($keyword) && $keyword !~ /^\s*$/) {
# ... set up connection to database (not shown) ...

# search_members($dbh, $keyword);

# ... disconnect (not shown) ...
}
```

The script communicates information to itself a little differently than db_browse.pl or score_browse.pl. It does not add a parameter to the end of a URL. Instead, the browser encodes the information in the form and sends it as part of a post request. However, CGI.pm makes it irrelevant how the information is sent, because param() returns the parameter value no matter how it was sent—just one more thing that CGI.pm does to make Web programming easier.

Keyword searches are performed by the search_members() function. It takes a database handle and the keyword as arguments, and then runs the search query and displays the list of matching member rows:

```
sub search_members
{
my ($dbh, $interest) = @_;

print p("Search results for keyword: " . escapeHTML($interest));
my $sth = $dbh->prepare(qq{
SELECT * FROM member WHERE interests LIKE ?
ORDER BY last_name, first_name
});

# look for string anywhere in interest field
$sth->execute ("%$interest%");
my $count = 0;
while (my $ref = $sth->fetchrow_hashref ())
{
    html_format_entry ($ref);
    $count++;
}
print p ("Number of matching entries: $count");
}
```

When you run the ushl_browse.pl script, you'll notice that each time you submit a keyword value, it's redisplayed in the form on the next page. This happens even though the script specifies an empty string as the value of the keyword field when it generates the form. The reason is that CGI.pm automatically fills in form fields with values from the script execution environment if they are present. If you want to defeat this behavior and make the field blank every time, include an override parameter in the textfield() call:

```
print textfield (-name => "keyword",
    -value => "",
    -override => 1,
    -size => 40);
```

search_members() uses a helper function html_format_entry() to display individual entries. That function is much like the one of the same name that we wrote earlier for the gen_dir.pl script. (See Section 8.3.1, "Generating the Historical League Directory.") However, whereas the earlier version of the function generated HTML by printing markup tags directly, the version used by ushl_browse.pl uses CGI.pm functions to produce the tags:

```
sub html_format_entry
{
my $entry_ref = shift;

# encode characters that are special in HTML
foreach my $key (keys (%{$entry_ref}))
{
    next unless defined ($entry_ref->{$key});
    $entry_ref->{$key} = escapeHTML ($entry_ref->{$key});
}
print strong ("Name: " . format_name ($entry_ref), br ());
my $address = "";
$address .= $entry_ref->{street}
    if defined ($entry_ref->{street});
$address .= ", " . $entry_ref->{city}
    if defined ($entry_ref->{city});
$address .= ". " . $entry_ref->{state}
    if defined ($entry_ref->{state});
$address .= " " . $entry_ref->{zip}
    if defined ($entry_ref->{zip});
print "Address: $address", br ()
    if $address ne "";
print "Telephone: $entry_ref->{phone}", br ()
    if defined ($entry_ref->{phone});
print "Email: $entry_ref->{email}", br ()
    if defined ($entry_ref->{email});
print "Interests: $entry_ref->{interests}", br ()
    if defined ($entry_ref->{interests});
print br ();
}
```

html_format_entry() uses the format_name() function to glue the first_name, last_name, and suffix column values together. It's identical to the function of the same name in the gen_dir.pl script.

### 8.4.6.2 Performing Searches Using a FULLTEXT Index

Historical League members may have multiple interests. If so, they are separated by commas in the interests column of the member table. For example:

```
Revolutionary War,Spanish-American War,Colonial period,Gold rush,Lincoln
```

Can you use ushl_browse.pl to search for rows that match any of several keywords? Sort of, but not really. You can enter several words into the search form, but rows won't match unless you construct a more complicated query that looks for a match on each word. A more flexible way to approach the interest-searching task is to use a FULLTEXT index. This section describes a script ush_ft_browse.pl that does so. For more information about MySQL's FULLTEXT capabilities, see Section 2.15, "Using FULLTEXT Searches."

Before you can use the member table for fulltext searching, it must be a MyISAM table. If you created member using some other storage engine, convert it to a MyISAM table with ALTER TABLE:

```
ALTER TABLE member ENGINE = MyISAM;
```

Next, it's necessary to index the member table properly. To do that, use the following statement:

```
ALTER TABLE member ADD FULLTEXT (interests);
```

That allows the interests column to be used for FULLTEXT searches. The ush_ft_browse.pl script in the sampdb distribution is based on ushl_browse.pl, and differs from it only in the search_members() function that constructs the search query. The modified version of the function looks like this:

```
sub search_members {
my ($dbh, $interest) = @_;
```
