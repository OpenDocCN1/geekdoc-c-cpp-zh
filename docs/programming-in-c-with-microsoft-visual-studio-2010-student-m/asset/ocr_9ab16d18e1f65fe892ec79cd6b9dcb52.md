4. Uncomment the code that creates a new `Queue<>` object named `printQueue` by using the `DocumentType` type to specify the type of the `Queue` object. This collection class stores items in a FIFO manner.

5. Uncomment the `AddDocumentToQueue` method. This method uses the generic type parameter to define the types that can be used as a parameter.

6. Uncomment the `PrintDocuments` method. This method removes items from the queue and calls the `Print` method on each item.

7. Open the Program.cs file, and then review the Program class.

The **Program** class currently creates three **Report** objects and three **ReferenceGuide** objects. The **Report** and **ReferenceGuide** classes both implement the **IPrintable** interface, but are not related in any other way.

8. Uncomment the code that creates a new instance of the **Printer** class by specifying the **Report** type and adds three reports to the print queue.

9. Uncomment the code that calls the **PrintDocuments** method on the **reportPrinter** object. This calls the method from the **Printer** class and removes each item from the print queue.

10. Uncomment the code that creates a new instance of the **Printer** class by specifying the **ReferenceGuide** type and adds three reference guides to the print queue.

11. Uncomment the code that calls the **PrintDocuments** method on the **referenceGuidePrinter** object. This calls the method from the **Printer** class and removes each item from the print queue.

12. Run the application.

13. Close the application.

14. Close Visual Studio.

**Question:** What happens if you attempt to use the wrong type when you call a method that uses a generic type?