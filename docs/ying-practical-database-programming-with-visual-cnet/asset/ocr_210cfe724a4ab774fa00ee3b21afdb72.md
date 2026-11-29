```
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace NonGenericLINQ
{
    public class Student
    {
        public string StudentName { get; set; }
        public int[] Scores { get; set; }
    }

    class Program
    {
        static void Main(string[] args)
        {
            ArrayList arrlist = new ArrayList();
            arrlist.Add(new Student { StudentName = "Svetlana Omelchenko", Scores = new int[] { 98, 92, 81, 60 });
            arrlist.Add(new Student { StudentName = "Claire O'Donnell", Scores = new int[] { 75, 84, 91, 39 });
            arrlist.Add(new Student { StudentName = "Sven Mortensen", Scores = new int[] { 88, 94, 65, 91 });
            arrlist.Add(new Student { StudentName = "Cesar Garcia", Scores = new int[] { 97, 89, 85, 82 });

            var query = from Student student in arrlist
                        where student.Scores[0] > 95
                        select student;

            foreach (Student s in query)
                Console.WriteLine(s.StudentName + ": " + s.Scores[0]);

            // Keep the console window open in debug mode.
            Console.WriteLine("Press any key to exit...");
            Console.ReadKey();
        }
    }
}
```

Figure 4.23 Coding for the example project NonGenericLINQ.

E. The foreach loop is used to pick up all query results one by one and assign it to the iteration variable s. A Console.WriteLine() method is executed to display each received data item, including the student's name and scores. This query process will continue until all data items have been retrieved from the ArrayList.

F. The two code lines here allow users to run this project in the Debugging mode. As you know, the Console window cannot be kept in the opening status if you run the project in the Debugging mode without these two lines of codes.

Since now you can Build and Run the project, the running result should be:

Svetlana Omelchenko: 98 Cesar Garcia: 97

A complete C# Console project named NonGenericLINQ can be found from the folder DBProjects(Chapter 4, which is located at the accompanying ftp site (see Chapter 1).

# 4.4.2 LINQ and Strings

LINQ can be used to query and transform strings and collections of strings. It can be especially useful with semistructured data in text files. LINQ queries can be combined