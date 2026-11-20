| Name | lblDate |
|---|---|
| Font Size | 12 |
| Text | [Blank] |

![](bbox=[0.405, 0.102, 0.795, 0.242])

When done, the form should look like this:

The label control cannot be seen.

+   4. Use this code in the frmDate Load method to populate the control with the month names: private void frmDate_Load(object sender, EventArgs e) {

```
dudMonth.Items.Add(" January");
dudMonth.Items.Add("February");
dudMonth.Items.Add("March");
dudMonth.Items.Add("April");
dudMonth.Items.Add("May");
dudMonth.Items.Add("June");
dudMonth.Items.Add("July");
dudMonth.Items.Add("August");
dudMonth.Items.Add("September");
dudMonth.Items.Add("October");
dudMonth.Items.Add("November");
dudMonth.Items.Add("December");
dudMonth.SelectedIndex = 0;
}
```

+   5. Use this code in the dudMonth SelectedItemChanged event to update date if month changes: private void dudMonth_SelectedItemChanged(object sender, EventArgs e) {

```
lblDate.Text = dudMonth.Text + " " + nudDay.Value.ToString(); }
```

+   6. Use this code in the nudDay ValueChanged event to update date if day changes: private void nudDay_ValueChanged(object sender, EventArgs e) {

```
lblDate.Text = dudMonth.Text + " " + nudDay.Value.ToString(); }
```