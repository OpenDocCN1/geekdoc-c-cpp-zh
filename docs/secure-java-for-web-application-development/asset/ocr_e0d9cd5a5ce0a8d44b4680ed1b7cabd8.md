+   All other characters are unsafe and are first converted into one or more bytes using some encoding scheme. Then each byte is represented by the three-character string "%xy", where xy is the two-digit hexadecimal representation of the byte. The recommended encoding scheme to use is UTF-8. However, for compatibility reasons, if an encoding is not specified, then the default encoding of the platform is used.

+   The URLDecoder class from the java.net package is a utility class for HTML form decoding. Likewise, this class also contains two static decode() methods for decoding a string from the application/x-www-form-urlencoded MIME format.

+   The conversion process is the reverse of that used by the URLEncoder class. It must be noted that all characters in the encoded string are assumed to be of the following: a through z, A through Z, 0 through 9, and ".", "-", "*", and "_". The character "%" is allowed but is interpreted as the start of a special escaped sequence.

Again, the following rules are applied in the conversion:

+   The alphanumeric characters a through z, A through Z, and 0 through 9 remain the same.

+   The special characters ".", "-", "*", and "_" remain the same.

+   The plus sign "+" is converted into a space character " ".

+   A sequence of the form "%xy" will be treated as representing a byte where xy is the two-digit hexadecimal representation of the 8 bits. Then, all substrings that contain one or more of these byte sequences consecutively will be replaced by the character(s) whose encoding would result in those consecutive bytes. The encoding scheme used to decode these characters may be specified or, if unspecified, the default encoding of the platform will be used.

# ## 10.3 Secure Database Queries

# ### 10.3.1 Need for Secure Database Access

Databases are the storehouses of critical information assets. Web applications, more often than not, employ databases for the storage of application data. Databases are storage repositories for a variety of information elements. These include user information, transaction information, master information (in the case of accounting and inventory masters), and a smorgasbord of different types of information queried by the application during the CRUD operations of the Web application—create, read, update, and delete.

Attackers have been successful at exploiting the way applications query the databases for information. Attackers are able to identify vulnerable implementations where the application's SQL queries are vulnerable to injection attacks and consequently are able to get access to the contents of the database. This attack is popularly known as an SQL injection attack.

SQL injection is an attack where an attacker inserts certain crafted SQL queries into the application that allow the attacker to gain access to the information contained in the database. In certain cases, SQL injection also successfully allows the attacker to gain access to certain restricted areas of the application. Attackers can also delete or insert information into database tables, thereby gaining access to key data elements and, in some cases, gain control over the entire database itself. SQL injection attacks happen because of the following reasons:

+   Dynamic use of data to construct SQL query