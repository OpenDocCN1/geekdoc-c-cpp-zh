# Writing XML Serialized Objects to a File

The program of Fig. 15.11 serializes an Accounts object to a text file. The program is similar to the one in Section 15.4, so we focus only on the new features. Line 9 imports the JAXB class from package javax.xml.bind. This package contains many related classes that implement the XML serializations we perform, but the JAXB class contains easy-to-use static methods that perform the most common operations.

```
// Fig. 15.11: CreateSequentialFile.java
// Writing objects to a file with JAXB and BufferedWriter.
import java.io.BufferedWriter;
import java.io.FileOutputStream;
import java.nio.file.Files;
import java.nio.file.Paths;
import java.util.NoSuchElementException;
import java.util.Scanner;
import javax.xml.bind.JAXB;

public class CreateSequentialFile {
   public static void main(String[] args) {
      // open clients.xml, write objects to it then close file
      try (BufferedWriter output =
         Files.newBufferedWriter(Paths.get("clients.xml"))) {

         Scanner input = new Scanner(System.in);

         // stores the Accounts before XML serialization
         Accounts accounts = new Accounts();

         System.out.printf("%s%n%s%n? ",
            "Enter account number, first name, last name and balance.",
            "Enter end-of-file indicator to end input:");

         while (input.hasNext()) { // loop until end-of-file indicator
            try {
               // create new record
               Account record = new Account(input.nextInt(),
                  input.next(), input.next(), input.nextDouble());

               // add to AccountList
               accounts.getAccounts().add(record);
            }
            catch (NoSuchElementException elementException) {
               System.err.println("Invalid input. Please try again.");
               input.nextLine(); // discard input so user can try again
            }
         }

         System.out.print("? ");

      } // write AccountList's XML to output
      JAXB.marshal(accounts, output);
   }
}
```