```
track = "Software Engineering";
}
// Create a CompSciStudent object.
CompSciStudent csStudent =
new CompSciStudent(name, id, track);
// Display the student's required hours.
requiredHoursLabel.Text =
csStudent.RequiredHours.ToString("n1");
}

private void exitButton_Click(object sender, EventArgs e)
{
// Close the form.
this.Close();
}
}
```

# Checkpoint

+   10.8 What is the purpose of an abstract class?
+   10.9 If a class is abstract, what cannot be done with the class?
+   10.10 If a class is derived from a base class that has an abstract method, what must the derived class do?
+   10.11 What must be done with an abstract property before it can be used?
+   10.12 How can you create an abstract read-only property?