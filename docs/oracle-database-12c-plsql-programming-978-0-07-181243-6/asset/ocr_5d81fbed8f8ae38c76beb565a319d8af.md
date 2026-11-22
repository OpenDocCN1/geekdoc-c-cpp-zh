After you create the virtual directory, you need to grant read permissions on the directory to the student CDB or PDB user. The syntax is

```
SQL> GRANT READ ON DIRECTORY generic TO student;
```

You have two available approaches to loading files, which the next two subsections discuss. One runs as a PL/SQL stored procedure on the server, and the other uses an external programming language. I’ve chosen PHP to demonstrate the external programming language.

# Reading Local Files into CLOB or NCLOB Columns

The next steps are reading the file and writing the data to the CLOB column. While a couple of small snippets could show the concepts adequately, a single working code example is provided so that you can cut and paste it right into your applications. The example uses NDS (Native Dynamic SQL). Check Chapter 13 if you’re curious about the mechanics of NDS.

The following load_clob_from_file procedure demonstrates how you do this:

```
SQL> CREATE OR REPLACE PROCEDURE load_clob_from_file
2   ( src_file_name   IN VARCHAR2
3   , table_name      IN VARCHAR2
4   , column_name     IN VARCHAR2
5   , primary_key_name IN VARCHAR2
6   , primary_key_value IN VARCHAR2 ) IS
7
8   /* Declare local variables for DBMS_LOB.LOADCLOBFROMFILE procedure. */
9   des_clob   CLOB;
10  src_clob   BFILE := BFILENAME('GENERIC',src_file_name);
11  des_offset NUMBER := 1;
12  src_offset NUMBER := 1;
13  src_size   INTEGER;
14  ctx_lang   NUMBER := dbms_lob.default_lang_ctx;
15  warning    NUMBER;
16
17  /* Define local variable for Native Dynamic SQL. */
18  stmt   VARCHAR2(2000);
19
20  BEGIN
21  /* Opening source file is a mandatory operation. */
22  IF   dbms_lob.fileexists(src_clob) = 1 AND NOT
23      dbms_lob.isopen(src_clob) = 1 THEN
24      src_size := dbms_lob.getlength(src_clob);
25      dbms_lob.open(src_clob,DBMS_LOB.READONLY);
26  END IF;
27
28  /* Assign dynamic string to statement. */
29  stmt := 'UPDATE '||table_name||
30      || ' SET ' ||column_name||' = empty_clob() ,
31      || ' WHERE '||primary_key_name||' = '''||primary_key_value||''' ,
32      || ' RETURNING '||column_name||' INTO :locator';
33
34  /* Run dynamic statement. */
35  EXECUTE IMMEDIATE stmt USING OUT des_clob;
```