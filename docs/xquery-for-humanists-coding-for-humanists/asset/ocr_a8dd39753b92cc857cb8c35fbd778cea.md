implement XQuery Update to provide that functionality. In practice, however, they do not.

The XQuery Update Facility 1.0 became a recommendation in March 2011. By that time (four years after XQuery 1.0 reached the same stage), many XML databases had developed their own facilities for updating data. Given the number of users who were already using these implementation-specific facilities, some databases did not adopt the final published version of XQuery Update. To add to the confusion, the W3C started preparing revisions to the XQuery Update Facility to make it compatible with XQuery 3.0 but never completed those revisions. Thus, the XQuery Update Facility 3.0 is available as a “Working Group Note” (which connotes a “draft” or “work in progress” rather than a permanent recommendation). Since it is available in some of the implementations we suggest, we will cover XQuery Update Facility 3.0.2 Before you attempt the exercises in this chapter, verify whether your XQuery processor supports the XQuery Update Facility recommendation and whether it implements the 3.0 feature set; for those using processors that do not support XQuery Update, we guide you with pointers on adapting the code and techniques you learn here.

# 9.1 Copying Data

To appreciate what XQuery Update brings to the table, let’s spend a little time looking at how you can add, remove, and rename information in elements in standard XQuery. Since altering the elements is not possible, we must effectively make copies of them with information added or removed.

Consider the case of metadata about a feature film. Say we have a <movie> element like the following:

```
<movie>
    <title>The Piano</title>
    <director>Jane Campion</director>
    <date>1993</date>
</movie>
```