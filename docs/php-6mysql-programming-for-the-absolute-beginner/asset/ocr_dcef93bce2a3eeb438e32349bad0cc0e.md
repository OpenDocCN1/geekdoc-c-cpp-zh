# Working with String Data in MySQL

Text values are usually stored in VARCHAR fields. These fields must include the number of characters allocated for the field. Both CHAR and VARCHAR fields have fixed lengths. The primary difference between them is what happens when the field contains a value shorter than the specified length.

Assume you declared a CHAR field to have a length of 10 with the following SQL segment:

```
firstName CHAR(10);
```

Later you store the value 'Andy' into the field. The field actually contains 'Andy '. (That is, Andy followed by six spaces.) CHAR fields pad any remaining characters with spaces. The VARCHAR field stores the number of characters needed up to a limit, and adds length data describing how long the data is. The VARCHAR field type is the one you use most often to store string data. CHAR is slightly more efficient if you know the exact length of the data and it won't change.

# DETERMINING THE LENGTH OF A VARCHAR FIELD

Data design is both a science and an art. Determining the appropriate length for your text fields is one of the oldest problems in data.

If you don't allocate enough room for your text data, you can cause a lot of problems for your users. I once taught a course called CLT SD WEB PRG because the database that held the course names didn't have enough room for the actual course name (Client-Side Web Programming). My students renamed it the Buy a Vowel course.

However, you can't make every text field a thousand characters long, either, because it would waste system resources. If you have a field that will usually contain only five characters and you allocate 100 characters, the drive still requires room for the extra 95 characters. If your database has thousands of entries, this can be a substantial cost in drive space. In a distributed environment, you have to wait for those unnecessary spaces to come across limited bandwidth.

It takes experimentation and practice to determine the appropriate width for your string fields. Test your application with real users so you can be sure you've made the right decision.