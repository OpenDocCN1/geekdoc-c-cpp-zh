(We already know that there are 3 columns from the above section)

If we can see numbers on the screen, it shows that the union worked.

# 4). Check for MySQL version

The address of the site now looks like: http://www.site.com/news.php?id=5 union all select 1,2,3/*

Let us say that the number 2 is on the screen and now for checking the version we will substitute the number 2 with '@@version' or 'version()'

The address will look something like this after adding the @@version. http://www.site.com/news.php?id=5 union all select 1,@@version,3/*

This will display something like 1.1.56-log or similar. This is the version of MySQL.

# 5). Getting table and column name

You must guess the names of the table and column in cases where the MySQL version found is <5.

Some common names for tables are admin/s, user/s, member/s etc.

Some common terms for columns are: username, user_name, usr, user, pass, pwd, password etc.

i.e. would be

http://www.site.com/news.php?id=5 union all select 1,2,3 from admin/*

If you can still see the number to on-screen it means that the table exists.

Here we can check column names by using the following address.