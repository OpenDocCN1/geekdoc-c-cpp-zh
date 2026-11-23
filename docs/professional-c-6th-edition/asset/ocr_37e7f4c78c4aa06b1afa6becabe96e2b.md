_(continued)_

```
// is not* greater than the element, so this is its new position.
data[j] = element;
}
```

The new code is certainly more verbose, but a reader unfamiliar with sorting algorithms would be much more likely to understand it with the comments included.

# # Commenting to Convey Meta-information

> > WARNING All meta-information mentioned in this section is from practices from the past. Nowadays, such meta-information is highly discouraged, as the use of a version control system, as discussed in Chapter 28, “Maximizing Software Engineering Methods”, is mandatory. Such a solution offers an annotated change history with revision dates, author names, and, if properly used, comments accompanying each modification, including references to change requests and bug reports. You should check in, or commit, each change request or bug fix separately with a descriptive comment. With such a system, you don’t need to manually keep track of such meta-information directly in the source code files.

In old legacy code bases, you might come across comments that were used to provide information at a higher level than the code itself. Such _meta-information_ provided details about the creation of the code without addressing the specifics of its behavior, such as the original author of each function, the date a piece of code was written, the specific feature a function addresses, the bug number that corresponds to a line of code, a reminder to revisit a possible problem in the code later, a change-log, and more. Here is an example:

```
// | Date | Change
// ----------------------------------------
// 2001-04-13 | REQ #005: <marcg> Do not normalize values.
// 2001-04-17 | REQ #006: <marcg> use nullptr instead of NULL.

// Author: marcg
// Date: 110412
// Feature: PRD version 3, Feature 5.10
// RecordID saveRecord(Record& record)
{
    if (im_databaseopen) { throw DatabaseNotOpenedException { }; }
    RecordId id { getDB() ->saveRecord(record) };
    if (id == -1) {
        // Added to address bug #142 - jamhii 110428
        record.setId(id);
    }
    // TODO: What if setId() throws an exception? - akashayr 110501
    return id;
}
```

However, it’s worth repeating, such legacy meta-information has no place in new code.