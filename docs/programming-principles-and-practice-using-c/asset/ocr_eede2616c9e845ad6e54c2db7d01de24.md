To check that, we modify row to make the text field a submatch so that we can recognize “Alle klasser”:

```
```cpp
int main()
{
    ifstream in("table.txt");    // input file
    if (!in) error("no input file");

    string line;                // input buffer
    int lineno = 0;

    regex header("^[\\w ]+{"     [\\w ]+}S";
    regex row("([\\w]+)("
        "\\d+){ " \\d+}{ " \\d+}$");

    if (getline(in,line)) {     // check header line
        boost::smatch matches;
        if (!boost::regex_match(line, matches, header)) {
            error("no header");
        }
    }

    // column totals:
    int boys = 0;
    int girls = 0;

    while (getline(in,line)) {
        ++lineno;
        smatch matches;
        if (!regex_search(line, matches, row))
            cerr << "bad line: " << lineno << '\n';

        if (in.eof()) cout << " at eof\n";

        // check row:
        int curr_boy = from_string<int>(matches[2]);
        int curr_girl = from_string<int>(matches[3]);
        int curr_total = from_string<int>(matches[4]);
        if (curr_boy+curr_girl != curr_total) error("bad row sum n");

        if (matches[1]=="Alle klasser") {   // last line
            if (curr_boy != boys) error("boys don't add up\n");
            if (curr_girl != girls) error("girls don't add up\n");
            if (!((in>>ws).eof())) error("characters after total line");
            return 0;
        }
    }
}
```
```