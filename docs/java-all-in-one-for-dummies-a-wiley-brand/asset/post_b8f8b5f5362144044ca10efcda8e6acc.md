
| Constructors | Description |
| :--- | :--- |
| `double readDouble()` | Reads a double value from the input stream. It throws `EOFException` and `IOException`. |
| `float readFloat()` | Reads a float value from the input stream. It throws `EOFException` and `IOException`. |
| `int readInt()` | Reads an int value from the input stream. It throws `EOFException` and `IOException`. |
| `long readLong()` | Reads a long value from the input stream. It throws `EOFException` and `IOException`. |
| `short readShort()` | Reads a short value from the input stream. It throws `EOFException` and `IOException`. |
| `String readUTF()` | Reads a string stored in UTF format from the input stream. It throws `EOFException`, `IOException`, and `UTFDataFormatException`. |

The following sections present programs that read and write data in a binary file named movies.dat that contains information about movies. Each record in this file consists of a UTF string containing the movie's title, an int representing the year when the movie was released, and a double representing the price paid for the movie at my local discount video store. Although the format of this file is different from that of the movies.txt file shown earlier in this chapter, the file contains the same data. Refer to the section “Reading Character Streams,” earlier in this chapter, to see a list of the movies in this file.

![](img/a7a3ea72276c112c1453bb006c12f3e8_779_0.png)

If you're unfamiliar with UTF, it is a standardized way of encoding characters in text files. The most commonly used forms of UTF are UTF-8, which encodes each character as a single byte, and UTF-16, which encodes each character as a 2-byte sequence. For more information, use your favorite search engine to search for UTF.

## Creating a DataInputStream

To read data from a binary file, you want to connect a DataInputStream object to an input file. To do that, you use a File object to represent the file, a FileInputStream object that represents the file as an input stream, a BufferedInputStream object that adds buffering to the mix, and finally a DataInputStream object to provide the methods that read various data types. The constructor for such a beast looks like this:

```
File file = new File("movies.dat");
DataInputStream in = new DataInputStream(
    new BufferedInputStream(
        new FileInputStream(file) ) );
```

If all this nesting makes you nauseous, you can use this format instead:

```
File file = new File("movies.dat");
FileInputStream fs = new FileInputStream(file);
BufferedInputStream bs = new BufferedInputStream(fs);
DataInputStream in = new DataInputStream(bs);
```

Either way, the effect is the same.

## Reading from a data input stream

With binary files, you don't read an entire line into the program and parse it into individual fields. Instead, you use the various read methods of the DataInputStream class to read fields one at a time. To do that, you have to know the exact sequence in which data values appear in the file.

Here's a code snippet that reads the information for a single movie and stores the data in variables:

```
String title = in.readUTF();
int year = in.readInt();
double price = in.readDouble();
```

All of the read methods throw EOFException if the end of the file is reached and IOException if an I/O error occurs, so you need to call these methods inside a try/catch block that catches these exceptions. The readUTF method also throws UTFDataFormatException, but that exception is a type of IOException, so you probably don't need to catch it separately.

The read methods usually are used in a while loop to read all the data from the file. When the end of the file is reached, EOFException is thrown. Then you can catch this exception and stop the loop. One way to do that is to use a boolean variable to control the loop, as follows:

```
boolean eof = false;
while (!eof)
{
    try
    {
        String title = in.readUTF();
        int year = in.readInt();
        double price = in.readDouble();
    } // do something with the data here
    catch (EOFException e)
    {
        eof = true;
    }
    catch (IOException e)
    {
        System.out.println("An I/O error "
            + "has occurred!");
        System.exit(0);
    }
}
```

Here the boolean variable eof is set to true when EOFException is thrown, and the loop continues to execute as long as eof is false.

After you read a line of data from the file, you can use Java's string-handling features to pull individual bits of data out of the line. In particular, you can use the split method to separate the line into the individual strings that are separated by tabs. Then you can use the appropriate parse methods to parse each string to its correct data type.

Here's a routine that converts a line read from the movies.txt file to the title (a string), year (an int), and price (a double):

```
String[] data = line.split("\t");
String title = data[0];
int year = Integer.parseInt(data[1]);
double price = Double.parseDouble(data[2]);
```

![](img/a7a3ea72276c112c1453bb006c12f3e8_781_0.png)

After the entire file has been read, you can close the stream by calling the close method, like this:

```
in.close();
```

This method also throws IOException, so you want to place it inside a try/catch block.

## Reading the movies.dat file

Now that you've seen the individual elements of reading data from a binary file, Listing 2-3 presents a complete program that uses these techniques. This program reads the movies.dat file, creates a Movie object for each title, year, and price value, and prints a line on the console for each movie. If you run this program, the output looks exactly like the output from the text-file version presented in the section “Reading the movies.txt file,” earlier in this chapter. (Note that you must first create the movies.dat file before you can run this program. The program that creates the movies.dat file is found later in this chapter, in Listing 2-4.)

## Listing 2-3: Reading from a Binary File

```
import java.io.*;
import java.text.NumberFormat;

public class ReadBinaryFile
{
   public static void main(String[] args)
   {
      NumberFormat cf =
         NumberFormat.getCurrencyInstance();

      DataInputStream in = getStream("movies.dat");

      boolean eof = false;
      while (!eof)
      {
         Movie movie = readMovie(in);
         if (movie == null)
            eof = true;
         else
         {
            String msg = Integer.toString(movie.year);
            msg += ": " + movie.title;
            msg += " (" + cf.format(movie.price) + ")";
            System.out.println(msg);
         }
      }
      closeFile(in);
   }
}
```

```
private static DataInputStream getStream(String name)
{
   DataInputStream in = null;
   try
   {
      File file = new File(name);
      in = new DataInputStream(
         new BufferedInputStream(
            new FileInputStream(file) ) );
   }
   catch (FileNotFoundException e)
   {
      System.out.println("The file doesn't exist.");
      System.exit(0);
   }
   return in;
}
```

```
private static Movie readMovie(DataInputStream in)
{
   String title = "";
   int year = 0;
   double price = 0.0;
```

Book VIII
Chapter 2
Working with
File Streams

## Listing 2-3 (continued)

```
try
{
    title = in.readUTF();
    year = in.readInt();
    price = in.readDouble();
}
catch (EOFException e)
{
    return null;
}
catch (IOException e)
{
    System.out.println("I/O Error");
    System.exit(0);
}
return new Movie(title, year, price);
}
private static void closeFile(DataInputStream in)
{
    try
    {
        in.close();
    }
    catch(IOException e)
    {
        System.out.println("I/O Error closing file.");
        System.out.println();
    }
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

```

The following paragraphs describe what each method in this program does:

- The main method is intentionally kept simple so that it can focus on controlling the flow of the program rather than doing the detail work of accessing the file. As a result, it calls a method named getStream to get a data input stream object to read the file. Then
