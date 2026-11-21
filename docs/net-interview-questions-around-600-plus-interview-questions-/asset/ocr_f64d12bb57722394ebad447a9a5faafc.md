# Kana Sensitivity

When Japanese kana characters Hiragana and Katakana are treated differently, it is called Kana sensitive.

# Width sensitivity

When a single-byte character (half-width) and the same character when represented as a double-byte character (full-width) are treated differently then it is width sensitive.

# (A) How do we define collation sequence for database and tables?

You can create a database with language specific collation sequence. For instance in the below create statement tblCustomer is created by Latin language collation sequence.

Create database tblCustomer collate Latin_General_BIN

You can also create tables with particular collation sequence. Below is the create table syntax for the same.

```
Create table tblCustomer
(
	[CustomerCode] char(10) COLLATE Albanian_CI_AI_KS_WS NULL,
	[EntryDate] [char] (8) COLLATE Korean_Wansung_Unicode_CS_AS_KS NOT NULL ,
	[CustAbbrev] [char] (2) COLLATE SQL_Latin1_General_CP1_CI_AS NOT NULL
)
```

# (A) Can we change the order in a select query with a specified collation sequence?

Yes we can specify a collate sequence in the order by clause. That will change the sort according to the collation defined in the order by claused.

ORDER BY

```
{
	order_by_expression
	[ COLLATE collation_name ]
	[ ASC | DESC ]
}[ ,...n ] ]
```

# (A) Can you list best practices for globalization and localization?

Below are the best practices while developing international language support software :

+   - Do not hardcode strings or user interface resources.
+   - Make sure your application depends on Unicode.
+   - When ever you read or write data from various encoding make sure you use the System.text namespace. Many programmers assume ASCII data.