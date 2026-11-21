4. In the design window, double-click the Button to expose the button1_Click() method and the other code behind the application.

5. After the Window1 class's opening brace, but before the definition of the constructor, add the following code. An array of Student objects is declared and the stuFile is defined.

```
const int MAX = 8;
Student[] stu = new Student[MAX];
System.IO.StreamReader stuFile =
    new System.IO.StreamReader("C:\C#\Chapter.17\Students.xml");
System.Xml.Serialization.XmlSerializer reader;
```

6. Within the Window1 constructor, after the call to InitializeComponent(), add the following statement that initializes the reader and deserializes the file, storing the records in the stu array:

```
reader = new
    System.Xml.Serialization.XmlSerializer(stu.GetType());
stu = (Student[])reader.Deserialize(stuFile);
```

7. Within the button1_Click() method, declare a String that can be used to compose a line of data. Then, in a loop, compose a series of Strings that contain student data and add each to the TextBox.

```
String line;
for(int x = 0; x < MAX; ++x)
{
    line = stu[x].FirstName + " " +
        stu[x].LastName + " " + stu[x].Gpa + "\n";
    textBox1.AppendText(line);
}
```

8. Save the project, then execute the program. Click the Get records button. Figure 17-44 shows the output that uses a typical set of data.

![](bbox=[0.45, 0.61, 0.8, 0.88])

9. Close Visual Studio.

Figure 17-44 Output of the ReadStudentRecords application