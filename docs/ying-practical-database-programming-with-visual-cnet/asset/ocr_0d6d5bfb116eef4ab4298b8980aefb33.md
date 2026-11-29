![](bbox=[0.106, 0.103, 0.642, 0.483])

Figure 9.35 Modified Faculty Web page.

```
protected void Page_Load(object sender, EventArgs e)
{
    if (!IsPostBack)
    {
        ComboName.Items.Add("Ying Bai");
        ComboName.Items.Add("Satish Bhalla");
        ComboName.Items.Add("Black Anderson");
        ComboName.Items.Add("David Cameron");
        ComboName.Items.Add("Jenny King");
        ComboName.Items.Add("Alice Brown");
        ComboName.Items.Add("Debby Angles");
        ComboName.Items.Add("Judy Wood");
        ComboMethod.Items.Add("Object Method");
        ComboMethod.Items.Add("Stored Procedure Method");
        ComboMethod.Items.Add("DataSet Method");
    }
}
```

Figure 9.36 Modified Page_Load method.

Your finished coding modification to the Page_Load() method should match the one shown in Figure 9.36. The new adding codes have been highlighted in bold. The next modification is to change the codes inside the Select button's Click method to access our Web Service to perform the data query actions against our sample database via the Web server.