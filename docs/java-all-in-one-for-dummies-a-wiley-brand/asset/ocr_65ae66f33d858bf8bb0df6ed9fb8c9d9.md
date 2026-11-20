installer that's appropriate for your Windows version, and then follow the onscreen instructions.)

![](bbox=[0.14, 0.18, 0.21, 0.26])

Script statements end with semicolons, which is about the only thing that SQL scripts have in common with Java scripts. Be aware, however, that the semicolon isn't required when you use SQL statements in a Java program. The semicolon is required only when you use SQL statements in a script or interactively from the MySQL Command Line Client program.

I don't have room in this book to provide a complete tutorial on writing scripts that create SQL databases. Instead, I present Listing 3-1 — a sample script that creates a database named movies, which I use in the rest of this chapter and the next one — and walk you through its most important lines.

# Listing 3-1: A Database Creation Script

```
drop database movies;
create database movies;
use movies;
create table movie (
 id int not null auto_increment,
 title varchar(50),
 year int,
 price decimal(8,2),
 primary key(id)
 );

insert into movie (title, year, price)
 values ("It's a Wonderful Life", 1946, 14.95 );
insert into movie (title, year, price)
 values ("Young Frankenstein", 1974, 16.95 );
insert into movie (title, year, price)
 values ("Star Wars", 1977, 17.95 );
insert into movie (title, year, price)
 values ("The Princess Bride", 1987, 16.95 );
insert into movie (title, year, price)
 values ("Glory", 1989, 14.95 );
insert into movie (title, year, price)
 values ("The Game", 1997,14.95 );
insert into movie (title, year, price)
 values ("Shakespeare in Love", 1998,19.95 );
insert into movie (title, year, price)
 values ("The Matrix", 1999, 18.95 );
insert into movie (title, year, price)
 values ("The King's Speech",2010,17.85 );
insert into movie (title, year, price)
 values("Star Trek Into Darkness",2013,19.95 );
```

The following paragraphs describe the important lines of this script: