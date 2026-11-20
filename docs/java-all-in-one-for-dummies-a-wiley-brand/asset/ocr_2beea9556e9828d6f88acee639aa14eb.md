# Writing to a binary stream

After you successfully connect a DataOutputStream to a file, writing data to it is simply a matter of calling the various write methods to write different data types to the file. The following code writes the data for a Movie object to the file:

```
out.writeUTF(movie.title);
out.writeInt(movie.year);
out.writeDouble(movie.price);
```

These methods throw IOException, of course. As a result, you have to enclose them in a try/catch block.

![](bbox=[0.15, 0.35, 0.25, 0.43])

If you included the BufferedOutputStream class in the stream, it accumulates data in its buffer until it decides to write the data to the hard drive. If you want, you can force the buffer to be written to the hard drive by calling the flush method, like this:

```
out.flush();
```

Also, when you finish writing data to the file, close the file by calling the close method, like this:

```
out.close();
```

The flush and close methods also throw IOException, so you need a try/catch block to catch the exception.

# Writing the movies.dat file

Listing 2-4 presents a program that writes the movies.dat file from an array of Movie objects whose values are hard-coded into the program.

# Listing 2-4: Writing to a Binary File

```
import java.io.*;

public class WriteBinaryFile
{
    public static void main(String[] args)
    {
        Movie[] movies = getMovies();
        DataOutputStream out = openOutputStream("movies.dat");
        for (Movie m : movies)
            writeMovie(m, out);
        closeFile(out);
    }

    private static Movie[] getMovies()
    {
        Movie[] movies = new Movie[10];
```