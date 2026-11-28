# Figure 11-89 The averagePriceButton control added to the form

![](bbox=[0.32, 0.13, 0.73, 0.39])

averagePriceButton

# Program 11-5 Completed Form1 code in the Product Queries application

```
1 using System;
2 using System.Collections.Generic;
3 using System.ComponentModel;
4 using System.Data;
5 using System.Drawing;
6 using System.Linq;
7 using System.Text;
8 using System.Threading.Tasks;
9 using System.Windows.Forms;
10
11 namespace Product_Queries
12 {
13 public partial class Form1 : Form
14 {
15 public Form1()
16 {
17 InitializeComponent();
18 }
19
20 private void productBindingNavigatorSaveItem_Click(object sender, EventArgs e)
21 {
22 this.Validate();
23 this.productBindingSource.EndEdit();
24 this.tableAdapterManager.UpdateAll(this.productDataSet);
25 }
26
27 private void Form1_Load(object sender, EventArgs e)
28 {
29 // TODO: This line of code loads data into the ...
30 this.productTableAdapter.Fill(this.productDataSet.Product);
31
32
33 }
34 }
```