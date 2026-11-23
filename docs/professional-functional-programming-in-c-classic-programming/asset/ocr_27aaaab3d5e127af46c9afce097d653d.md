```
"insert into people(id, name) values(0, '()'*", id, name));

exec(1, "Mary");
exec(2, "Jane");
exec(3, "Willy");
exec(4, "Susan");
exec(5, "Bill");
exec(6, "Jennifer");
exec(7, "John");
exec(8, "Anna");
exec(9, "Bob");
exec(10, "Mary");

trans.Commit();
}
finally {
    conn.Close();
}
}
}
```

There are several advantages to this simpler approach. First, it's short — the shortest of the options mentioned. Second, it doesn't use curried format, which simplifies the call syntax in C#. Third, it uses a closure directly to keep the transaction parameter available. The previous example went a step too far when it came to that parameter — because the function is only for reuse locally, there's no need to have a transaction parameter in the first place.

Overall, an interesting example of functional modularization in a form that can be applied to everyday coding.

# SUMMARY

The functional techniques shown in this chapter are especially interesting because they are in a “sweet spot” that makes them applicable to many everyday scenarios. The syntax these techniques use is not as esoteric as some more extreme scenarios tend to use, and there is no major algorithmic rethinking required either. You can find applications for such techniques in any program code.