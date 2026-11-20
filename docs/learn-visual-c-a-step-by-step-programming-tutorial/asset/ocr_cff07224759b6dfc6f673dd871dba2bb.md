![](bbox=[0.35, 0.01, 0.65, 0.23])

+   4. Add this line at the top of the code window with the other using statements: using System.IO;

+   5. Use this code in the btnRead Click event: private void btnRead_Click(object sender, EventArgs e)

```
{
    int v1;
    string v2;
    double v3;
    int v4;
    bool v5;
    string v6;
    // open file
    lstInput.Items.Clear();
    StreamReader inputFile = new StreamReader(Application.StartupPath + "\\test2.txt"); v1 = Convert.ToInt32(inputFile.ReadLine());
    v2 = inputFile.ReadLine();
    v3 = Convert.ToDouble(inputFile.ReadLine());
    v4 = Convert.ToInt32(inputFile.ReadLine());
    v5 = Convert.ToBoolean(inputFile.ReadLine());
    v6 = inputFile.ReadLine();
    lstInput.Items.Add("v1 = " + v1.ToString());
    lstInput.Items.Add("v2 = " + v2.ToString());
    lstInput.Items.Add("v3 = " + v3.ToString());
    lstInput.Items.Add("v4 = " + v4.ToString());
    lstInput.Items.Add("v5 = " + v5.ToString());
    lstInput.Items.Add("v6 = " + v6.ToString());
    inputFile.Close();
}
```

This code opens the file, then reads and converts the six variables. The variable values are written in the