```
int main()
{
    Mail_file mfile("my-mail-file.txt"); // initialize mfile from a file

    // first gather messages from each sender together in a multimap:

    multimap<string, const Message*> sender;

    for (Mess_iter p = mfile.begin(); p!=mfile.end(); ++p) {
        const Message& m = *p;
        string s;
        if (find_from_addr(&m,s))
            sender.insert(make_pair(s,&m));
    }

    // now iterate through the multimap
    // and extract the subjects of John Doe's messages:

    typedef multimap<string, const Message*>::const_iterator MCI;
    pair<MCI,MCI> pp = sender.equal_range("John Doe");
    for(MCI p = pp.first; p!=pp.second; ++p)
        cout << find_subject(p->second) << '\n';
}
```

Let us examine the use of maps in detail. We used a multimap (§20.10, §B.4) because we wanted to gather many messages from the same address together in one place. The standard library multimap does that (makes it easy to access elements with the same key). Obviously (and typically), we have two parts to our task:

+   - Build the map.
+   - Use the map.

We build the multimap by traversing all the messages and inserting them into the multimap using insert():

```
for (Mess_iter p = mfile.begin(); p!=mfile.end(); ++p) {
    const Message& m = *p;
    string s;
    if (find_from_addr(&m,s))
        sender.insert(make_pair(s,&m));
}
```