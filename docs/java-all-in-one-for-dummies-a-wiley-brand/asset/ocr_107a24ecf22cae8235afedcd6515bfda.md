```
private static BufferedReader getReader(
 String name)
{
 BufferedReader in = null;
 try
 {
 File file = new File(name);
 in = new BufferedReader(
 new FileReader(file) );
 }
 catch (FileNotFoundException e)
 {
 System.out.printIn(
 "The file doesn't exist.");
 System.exit(0);
 }

 return in;
}
```

```
private static Movie readMovie(BufferedReader in)
{
 String title;
 int year;
 double price;
 String line = "";
 String[] data;
 try
 {
 line = in.readLine();
 }
 catch (IOException e)
 {
 System.out.printIn("I/O Error");
 System.exit(0);
 }
 if (line == null)
 return null;
 else
 {
 data = line.split("\t");
 title = data[0];
 year = Integer.parseInt(data[1]);
 price = Double.parseDouble(data[2]);
 return new Movie(title, year, price);
 }
 }
}
```

Listing 2-7 shows the code for the ListMovie servlet class.