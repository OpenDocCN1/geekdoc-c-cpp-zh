# Some of the generated code in the Designer.cs file for the form

```
#region Windows Form Designer generated code

/// <summary>
/// Required method for Designer support - do not modify
/// the contents of this method with the code editor.
/// </summary>
private void InitializeComponent()
{
    this.btnCalculate = new System.Windows.Forms.Button();
    this.txtInterestRate = new System.Windows.Forms.TextBox();
    this.txtMonthlyInvestment = new System.Windows.Forms.TextBox();
    ...
    // btnCalculate
    this.btnCalculate.Location = new System.Drawing.Point(54, 126);
    this.btnCalculate.Name = "btnCalculate";
    this.btnCalculate.Size = new System.Drawing.Size(75, 23);
    this.btnCalculate.TabIndex = 18;
    this.btnCalculate.Text = "&Calculate";
    this.btnCalculate.Click +=
        new System.EventHandler(this.btnCalculate_Click);
    // txtInterestRate
    ...
    this.txtInterestRate.Location = new System.Drawing.Point(132, 37);
    this.txtInterestRate.Name = "txtInterestRate";
    this.txtInterestRate.Size = new System.Drawing.Size(84, 20);
    this.txtInterestRate.TabIndex = 16;
    this.txtInterestRate.TextChanged +=
        new System.EventHandler(this.ClearFutureValue);
    // txtMonthlyInvestment
    ...
    this.txtMonthlyInvestment.Location = new System.Drawing.Point(132, 9);
    this.txtMonthlyInvestment.Name = "txtMonthlyInvestment";
    this.txtMonthlyInvestment.Size = new System.Drawing.Size(84, 20);
    this.txtMonthlyInvestment.TabIndex = 15;
    this.txtMonthlyInvestment.TextChanged +=
        new System.EventHandler(this.ClearFutureValue);
    ...
}

#endregion

private System.Windows.Forms.Button btnCalculate;
private System.Windows.Forms.TextBox txtInterestRate;
private System.Windows.Forms.TextBox txtMonthlyInvestment;
...
```

# Description

+   • The InitializeComponent method creates an instance of each control on the form, assigns each control to a variable, sets the properties of each control, and wires control events to the appropriate event handlers.