

```java
File file = new File("movies.txt");
PrintWriter out =
    new PrintWriter(
        new BufferedWriter(
            new FileWriter(file), true); //mode flush
```

![](img/a7a3ea72276c112c1453bb006c12f3e8_774_0.png)

If all these nested constructors make your head spin, you can always construct each object separately and use variables to keep track of them. Here’s an example that does just that, and also turns on append mode for FileWriter and flush mode for PrintWriter:

```java
FileWriter fw = new FileWriter(file, true);
BufferedWriter bw = new BufferedWriter(fw);
PrintWriter out = new PrintWriter(bw, true);
```

If you find this coding technique easier to understand, by all means use it.

## Writing to a character stream

After you successfully connect a character stream to a file, writing data to it is as easy as writing text to the console. You just use the print and println methods exactly as though you were writing to the console.

One minor complication is that if you’re writing data to a text file in a delimited format, you have to include statements that write the delimiter characters to the file. Suppose (for example) that the title and year of a movie that you want to write to the text file are stored in String variables named title and year. This snippet of code writes these fields with a tab delimiter between them:

```java
System.out.print(title);
System.out.print("\t");
System.out.println(year);
```

Here the last item to be written is written with the println method rather than the print method. That ends the current line.

If you prefer to be a little more efficient, you can build a string representing the entire line and then write the line all at once, as follows:

```java
String line = title + "\t" + year;
System.out.println(line);
```

This method is a little more efficient than the preceding version, but not as much as you’d think. In most cases, BufferedWriter holds your text in a buffer until the println method is called anyway.

![](img/a7a3ea72276c112c1453bb006c12f3e8_774_1.png)

If you didn’t specify the flush option when you created the PrintWriter object, you can still periodically force any data in the buffer to be written to the hard drive by calling the flush method, as follows:

```java
out.flush();
```

Also, when you're finished writing data to the file, you can close the file by calling the close method, like this:

```java
out.close();
```

## Writing the movies.txt file

Listing 2.2 shows a complete program that writes lines to a text file. The data written is taken from an array that's hard-coded into the file, but you can easily imagine how to obtain the data from the user by prompting for console input or using text fields in a Swing application. (For full coverage of Swing, see Book VI.)

### Listing 2.2: Writing to a Text File

```java
import java.io.*;

public class WriteFile
{
   public static void main(String[] args)
   {
      Movie[] movies = getMovies();

      PrintWriter out = openWriter("movies2.txt");
      for (Movie m : movies)
         writeMovie(m, out);
      out.close();
   }

   private static Movie[] getMovies()
   {
      Movie[] movies = new Movie[10];

      movies[0] = new Movie("It's a Wonderful Life",
         1946, 14.95);
      movies[1] = new Movie("Young Frankenstein",
         1974, 16.95);
      movies[2] = new Movie("Star Wars",
         1977, 17.95);
      movies[3] = new Movie("The Princess Bride",
         1987, 16.95);
      movies[4] = new Movie("Glory",
         1989, 14.95);
      movies[5] = new Movie("The Game",
         1997, 14.95);
      movies[6] = new Movie("Shakespeare in Love",
         1998, 19.95);
      movies[7] = new Movie("Zombieland",
         2009, 18.95);
      movies[8] = new Movie("The King's Speech",
         1997, 19.95);
      movies[9] = new Movie("Star Trek Into Darkness",
         1997, 19.95);
      return movies;
   }

   private static PrintWriter openWriter(String name)
   {
       try
       {
           File file = new File(name);
           PrintWriter out =
           new PrintWriter(
           new BufferedWriter(
           new FileWriter(file), true);
           return out;
       }
       catch (IOException e)
       {
           System.out.println("I/O Error");
           System.exit(0);
       }
       return null;
   }

   private static void writeMovie(Movie m,
   PrintWriter out)
   {
       String line = m.title;
       line += "\t" + Integer.toString(m.year);
       line += "\t" + Double.toString(m.price);
       out.println(line);
   }

   private static class Movie
   {
       public String title;
       public int year;
       public double price;

       public Movie(String title, int year, double price)
       {
           this.title = title;
           this.year = year;
           this.price = price;
       }
   }
}
```

Because all the coding elements in this program have already been explained in this chapter, the following paragraphs just provide a road map to the major part of the program:

The main method begins by calling a method named getMovies, which returns an array of Movie objects to be written to the file. (The Movie class is defined as an inner class later in the program.) Then it calls openWriter, which creates a PrintWriter object that the program can use to write data to the file. Next, it uses an enhanced for loop to call the writeMovie method for each movie in the array. This method accepts a Movie object that contains the movie to be written and a PrintWriter object to write the movie to. Finally, the PrintWriter is closed.

The getMovies method returns an array of Movie objects that are written to a file. In a real-life program, you'd probably do something other than hard-code the movie information in this method. You might prompt the user to enter the data, for example, or use a Swing frame to get the data.

The openWriter method creates a PrintWriter object for the filename passed to it as a parameter. The PrintWriter uses a buffer that's flushed each time println is called.

The writeMovie method accepts as parameters a Movie object to be written and the PrintWriter to which the movie should be written. It creates a string that includes the title, a tab, the year, another tab, and the price; then it writes the string to the file.

The Movie class is an inner class that defines a movie object. This class simply consists of three public fields (title, year, and price) and a constructor that initializes the fields.

## Reading Binary Streams

Binary streams, used to store data in raw binary format rather than in text format, are a bit tougher to read than character streams. The biggest obstacle to pass when you're reading a binary stream is that you need to know exactly the type of each item that was written to the file. If any incorrect data is in the file, the program won't work, so you need to ensure that the file contains the data your program expects it to contain.

To read a binary file, you usually work with the following classes:

- File: Once again, you use the File class to represent the file itself.
- FileInputStream: FileInputStream is what connects the input stream to a file.
- BufferedInputStream: This class adds buffering to the basic FileInputStream, which improves the stream's efficiency and gives it a moist and chewy texture.

**DataInputStream:** This class is the one you actually work with to read data from the stream. The other Stream classes read a byte at a time. This class knows how to read basic data types, including primitive types and strings.

Table 2-3 lists the vital constructors and methods of these classes.

| Constructors | Description |
|---|---|
| BufferedInputStream (InputStream in) | Creates a buffered input stream from any object that extends the InputStream class. Typically you pass this constructor a FileInputStream object. |
| DataInputStream (InputStream in) | Creates a data input stream from any object that extends the InputStream class. Typically you pass this constructor a BufferedInputStream object. |
| FileInputStream File (File file) | Creates a file input stream from the specified object. It throws FileNotFoundException if the file doesn't exist or if it's a directory rather than a file. |
| FileInputStream(String path) | Creates a file input stream from the specified pathname. It throws FileNotFoundException if the file doesn't exist or if it's a directory rather than a file. |
| DataInputStream Methods | Description |
| boolean readBoolean() | Reads a boolean value from the input stream. It throws EOFException and IOException. |
| byte readByte() | Reads a byte value from the input stream. It throws EOFException and IOException. |
| char readChar() | Reads a char value from the input stream. It throws EOFException and IOException. |

