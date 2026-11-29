# Chapter 4: Common Memory Problems

```
public AmortizationScheduleItem <monthlyDetail>5_b;

public decimal <monthPrincipal>5__a;
public decimal <totalInterest>5__6;
public decimal interestRate;
public decimal monthlyPayment;
public DateTime startingDate;
public int term;

// Methods
[DebuggerHidden]
public <CalculatePayments>d__5(int <>1__state)
{
    this.<>1__state = <>1__state;
    this.<>1__initialThreadId = Thread.CurrentThread.ManagedThreadId;
}

private bool MoveNext()
{
    switch (this.<>1__state)
    {
    case 0:
        this.<>1__state = -1;
        this.<totalInterest>5__6 = 0M;
        this.<balanceamount>5__7 = this.principal;
        this.<count>5__8 = 0;
        while ((this.<count>5__8 < (this.term - 1)))
        {
            this.<monthInterest>5__9 = this.principal *
            ((this.interestRate / 100M) * 0.08333M);
            this.<monthPrincipal>5__a = this.monthlyPayment -
            this.<monthInterest>5__9;
            this.<totalInterest>5__6 += this.<monthInterest>5__9;
            this.<principal> = this.<monthPrincipal>5__a;
            this.<balanceamount>5__7 -= this.<monthPrincipal>5__a;
            this.<>g__initLocal4 = new AmortizationScheduleItem();
            this.<>g__initLocal4.Date =
            this.startingDate.AddMonths(this.<count>5__8);
            this.<>g__initLocal4.Balance =
            this.<balanceamount>5__7;
            this.<>g__initLocal4.PrincipalPaid =
            this.<monthPrincipal>5__a;
            this.<>g__initLocal4.InterestPaid =
            this.<monthInterest>5__9;
```