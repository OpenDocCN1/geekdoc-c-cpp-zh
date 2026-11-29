```
// Fig. 17.14: LINQToFileDirectoryForm.cs
// Using LINQ to search directories and determine file types.
using System;
using System.Collections.Generic;
using System.Linq;
using System.Windows.Forms;
using System.IO;

namespace LINQToFileDirectory
{
   public partial class LINQToFileDirectoryForm : Form
   {
      // store extensions found, and number of each extension found
      Dictionary<string, int> found = new Dictionary<string, int>();

      // parameterless constructor
      public LINQToFileDirectoryForm()
      {
         InitializeComponent();
      }

      // handles the Search Directory Button's Click event
      private void searchButton_Click(object sender, EventArgs e)
      {
         // check whether user specified path exists
         if (!string.IsNullOrEmpty(pathTextBox.Text) &&
            !Directory.Exists(pathTextBox.Text))
         {
            // show error if user does not specify valid directory
            MessageBox.Show("Invalid Directory", "Error",
               MessageBoxButtons.OK, MessageBoxIcon.Error);
         }
         else
         {
            // directory to search; if not specified use current directory
            string currentDirectory =
               (!string.IsNullOrEmpty(pathTextBox.Text)) ?
               pathTextBox.Text : Directory.GetCurrentDirectory();

            directoryTextBox.Text = currentDirectory; // show directory

            // clear TextBoxes
            pathTextBox.Clear();
            resultsTextBox.Clear();

            SearchDirectory(currentDirectory); // search the directory

            // allow user to delete .bak files
            CleanDirectory(currentDirectory);

            // summarize and display the results
            foreach (var current in found.Keys)
            {

```