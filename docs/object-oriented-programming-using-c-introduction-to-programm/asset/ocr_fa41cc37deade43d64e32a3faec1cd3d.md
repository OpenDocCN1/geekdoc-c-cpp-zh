# # USING A static FIELD

In the following set of steps, you use a private static class variable to keep track of how many objects have been initialized. You will use a public static function to display the private static variable.

+   1. Open a new file in your C++ editor. Type the necessary #include and using statements, and begin a class that holds information about business letters you write. For simplicity, this class contains just three private fields: the title and last name of the recipient and a count of how many letters have been sent. (A real-life class might also include the recipient’s mailing address data.)
+   
+   ```cpp
+   #include<iostream>
+   #include<string>
+   using namespace std;
+   class Letter
+   {
+      private:
+         string title;
+         string recipient;
+         static int count;
+   ```

+   2. Include three functions in the public section of the class—one to set the recipient data, one to display the letter greeting, and one to display the count of letters that have been sent. The displayCount() function is static because it will be used without an object to display the static field.
+   
+   ```cpp
+   public:
+      void setRecipient(string, string);
+      void displayGreeting();
+      static void displayCount();
+   };
+   ```

+   3. Initialize the Letter count to zero. This statement is placed outside the body of the class definition.
+   
+   ```cpp
+   int Letter::count = 0;
+   ```

+   4. Write the setRecipient() function. This function is a member of the Letter class, so you use the class name and scope resolution operator in the function heading. The function sets the title and name of the Letter recipient with parameter values that are passed into it. Because the identifier for the name argument is the same as a field in the class, the this pointer is used to refer to the object’s field. The setRecipient() function also adds 1 to the count of letters sent.
+   
+   ```cpp
+   void Letter::setRecipient(string title, string name)
+   {
+      this->title = title;
+      recipient = name;
+      ++count;
+   }
+   ```