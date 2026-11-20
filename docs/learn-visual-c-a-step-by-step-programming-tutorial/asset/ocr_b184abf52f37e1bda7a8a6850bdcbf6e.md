```
if (monthNumber ! = months)
{
    p = paymentAmount - i;
    balance -= p;
}
else
{
    // Adjust last payment to payoff balance
    paymentAmount = balance + i;
    p = balance;
    balance = 0;
}
// Create new row
myRow = myPayments.NewRow();
myRow[0] = monthNumber;
myRow[1] = String.Format("{0:f2}", paymentAmount); myRow[2] = String.Format("{0:f2}", p);
myRow[3] = String.Format("{0:f2}", i);
myRow[4] = String.Format("{0:f2}", balance); myPayments.Rows.Add(myRow);
monthNumber++;
}
while (monthNumber <= months);
// bind data table to grid
grdPayment.Visible = true;
grdPayment.DataSource = new DataView(myPayments); grdPayment.DataBind();
}
```

4. Save and run the application. (This application is saved in the Example 11-5 folder in the LearnVCS/VCS Code/Class 11 folder). Input some values and click Compute Payment. The data grid should be filled with the repayment information. With the example numbers from before, my