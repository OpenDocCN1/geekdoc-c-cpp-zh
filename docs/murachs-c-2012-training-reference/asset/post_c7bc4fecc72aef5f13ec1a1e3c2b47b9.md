
## The basic syntax for creating a StreamWriter object

```
new StreamWriter(stream)
```

## Common methods of the StreamWriter class

| Method | Description |
| :--- | :--- |
| Write(data) | Writes the data to the output stream. |
| WriteLine(data) | Writes the data to the output stream and appends a line terminator (usually a carriage return and a line feed). |
| Close() | Closes the StreamWriter object and the associated FileStream object. |

## Code that writes data from a collection of Product objects to a text file

```
StreamWriter textOut =
     new StreamWriter(
     new FileStream(path, FileMode.Create, FileAccess.Write));

foreach (Product product in products)
{
     textOut.Write(product.Code + "|");
     textOut.Write(product.Description + "|");
     textOut.WriteLine(product.Price);
}
textOut.Close();
```

## Description

- You can use the Write and WriteLine methods of a StreamWriter object to write data to a text file. If the data type that’s passed to these methods isn’t already a string, these methods will call the ToString method of the data type to convert it to a string before they write the data.
- If the fields that make up a record are stored in individual variables, you need to concatenate these variables to construct each record and you need to add special characters to delimit each field. However, since the WriteLine method adds the line terminator automatically, you can use it to end each record.

## How to read a text file

Figure 21-6 shows how to use the StreamReader class to read data from a text file. To create a StreamReader object, you can use a FileStream object as the argument. Then, you can use the methods shown in this figure to work with the StreamReader object.

The three Read methods let you read a single character, a single line of data (a record), or all of the data from the current position to the end of the file. In most cases, though, you’ll use the ReadLine method to read one record at a time. You can also use the Peek method to see if there is additional data in the file before you read from it, and you can use the Close method to close the stream reader and file stream when you’re done with them.

The example shows how you can use a stream reader to read the data in a file one record at a time. After the file stream and stream reader are created, a while loop is used to read the records in the file. The condition on this loop uses the Peek method to check that there is at least one more character. If there is, the ReadLine method reads the next record in the file into a string and that string is parsed into the individual fields. Then, each field is stored in one of the properties of a Product object, and each Product object is stored in a List<> collection. When all of the records have been read, the Close method of the stream reader is used to close the StreamReader and FileStream objects.

Note in this example that the FileStream object is instantiated in OpenOrCreate mode. Then, if the file exists, it is opened. Otherwise, a new file is created with no records in it. In either case, the code that follows works because it peeks into the file before it tries to read the data. If the file is empty, no records are read.

## The basic syntax for creating a StreamReader object

```
new StreamReader(stream)
```

## Common methods of the StreamReader class

| Method | Description |
| :--- | :--- |
| Peek() | Returns the next available character in the input stream without advancing to the next position. If no more characters are available, this method returns -1. |
| Read() | Reads the next character from the input stream. |
| ReadLine() | Reads the next line of characters from the input stream and returns it as a string. |
| ReadToEnd() | Reads the data from the current position in the input stream to the end of the stream and returns it as a string. This is typically used to read the contents of an entire file. |
| Close() | Closes both the StreamReader object and the associated FileStream object. |

## Code that reads data from a text file into a collection of Product objects

```
StreamReader textIn =
    new StreamReader(
        new FileStream(path, FileMode.OpenOrCreate, FileAccess.Read));

List<Product> products = new List<Product>();
while (textIn.Peek() != -1)
{
    string row = textIn.ReadLine();
    string[] columns = row.Split('|');
    Product product = new Product();
    product.Code = columns[0];
    product.Description = columns[1];
    product.Price = Convert.ToDecimal(columns[2]);
    products.Add(product);
}
textIn.Close();
```

## Description

- You use a StreamReader object to read data from a text file. Because the records in most text files end with a line terminator (usually a carriage return and a line feed), you'll typically use the ReadLine method to read one record at a time.
- If the fields in a record are delimited by special characters, you need to parse the fields using the techniques of chapter 9.
- You can use the Peek method to determine if the input stream is positioned at the end of the stream.

## A class that works with a text file

In chapter 12, you learned how to develop an application that used a business class named Product. You also learned how to use two static methods in a database class named ProductDB to get the data for Product objects and to save the data for Product objects. However, you didn't learn how to code those database methods.

Now, in figure 21-7, you can see a ProductDB class that implements those methods using a text file. To start, the using statements specify the System.Collections.Generic and System.IO namespaces. That makes it easier to write the code that works with the generic List<> collection that stores the Product objects, and it makes it easier to work with the input and output streams. Then, this class provides two constants that specify the path for the directory and the path for the text file. This makes those constants available to all of the methods in the class.

The GetProducts method reads the product data from the file, stores that data in a List<> of Product objects, and returns the List<> collection. After the StreamReader object and the List<> object are created, the whole loop reads the data in the file and stores the Product objects in the List<> collection as described in the previous figure. When the loop ends, the StreamReader and FileStream objects are closed, and the method returns the List<> object. At least that's the way this method works if the file already exists.

Note, however, that the GetProducts method also works if the directory or file doesn't exist when the method is executed. This situation could occur the first time an application is run. In that case, the method creates the directory if the directory doesn't exist, and it creates an empty file if the file doesn't exist. Then, the code that follows will still work, but it won't read any records.

In contrast, the SaveProducts method writes the data in the Product objects that are stored in the List<> collection to the file. To start, this method accepts a List<> of Product objects. Then, this method writes each Product object to the file. Because the FileStream object is instantiated in Create mode, the Product objects will be written to a new file if the file doesn't already exist and they will overwrite the old file if it does exist.

To keep the emphasis on the code for file I/O, this class doesn't include exception handling. In a production application, though, you wouldn't probably add exception handling to a class like this. That way, the exceptions can be caught and handled close to their source, which often helps to reduce the amount of exception handling code that's necessary for an application.

## A class that works with a text file

```
using System;
using System.IO;
using System.Collections.Generic;

namespace ProductMaintenance
{
    public class ProductDB
    {
        private const string dir = @"C:\C# 2012\Files\";
        private const string path = dir + "Products.txt";

        public static List<Product> GetProducts()
        {
            if (!Directory.Exists(dir))
                Directory.CreateDirectory(dir);

            StreamReader textIn =
                new StreamReader(
                    new FileStream(path, FileMode.OpenOrCreate, FileAccess.Read));

            List<Product> products = new List<Product>();
            while (textIn.Peek() != -1)
            {
                string row = textIn.ReadLine();
                string[] columns = row.Split('|');
                Product product = new Product();
                product.Code = columns[0];
                product.Description = columns[1];
                product.Price = Convert.ToDecimal(columns[2]);
                products.Add(product);
            }
            textIn.Close();

            return products;
        }

        public static void SaveProducts(List<Product> products)
        {
            StreamWriter textOut =
                new StreamWriter(
                    new FileStream(path, FileMode.Create, FileAccess.Write));

            foreach (Product product in products)
            {
                textOut.Write(product.Code + "|");
                textOut.Write(product.Description + "|");
                textOut.WriteLine(product.Price);
            }
            textOut.Close();
        }
    }
}
```

Figure 21-7 A class that works with a text file
