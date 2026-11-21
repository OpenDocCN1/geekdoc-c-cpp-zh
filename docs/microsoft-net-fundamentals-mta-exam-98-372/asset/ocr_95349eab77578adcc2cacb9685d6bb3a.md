# # Using try-catch-finally

The finally block is used in association with the try block. The finally block is always executed regardless of whether an exception is thrown. The finally block is often used to write clean-up code.

When the exception occurs, it often means that some lines of code after the exception occurred were not executed. This can often leave your program in a dirty or unstable state. You can use the finally statement to guarantee that certain cleanup code is always executed. This can involve closing connections, releasing resources, or setting upper values to their expected values. The finally block can immediately follow the try block if no exception handling other than cleanup is needed. More frequently, the finally block follows the last catch block so that exceptions can be handled as well. Let's look at the code in the following exercise:

# ## USE TRY-CATCH-FINALLY

GET READY. To use try-catch-finally, perform the following steps:

+   1. Create a new console application project named TryCatchFinally.
+   2. Add the following using directive to the Program.cs file:
+      using System.IO;
+   3. Add the following code to the Main method of the Program.cs class:
+      TryCatchFinallyTest();
+   4. Add the following method to the Program.cs class:
+      private static void TryCatchFinallyTest()
+      {
+          StreamReader sr = null;
+          try
+          {
+              sr = File.OpenText(@"c:\data.txt");
+              Console.WriteLine(sr.ReadToEnd());
+          }
+          catch (FileNotFoundException fnfe)
+          {
+              Console.WriteLine(fnfe.Message);
+          }
+          catch (Exception ex)
+          {
+              Console.WriteLine(ex.Message);
+          }
+          finally
+          {
+              if (sr != null)
+              {
+                  sr.Close();
+              }
+              Console.WriteLine("The finally block ran");
+          }
+      }