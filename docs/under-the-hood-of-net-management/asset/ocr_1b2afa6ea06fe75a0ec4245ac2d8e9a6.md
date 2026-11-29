```
this.<>g__initLocal4.Payment = this.monthlyPayment;
this.<>g__initLocal4.TotalInterest =
this.<totalInterest>5__6;
this.<monthlyDetail>5__b = this.<>g__initLocal4;
this.<>2_current = this.<monthlyDetail>5__b;
this.<>1_state = 1;
return true;
Label_0190:
this.<>1_state = -1;
this.<count>5__8++;
}
break;

case 1:
goto Label_0190;
}
return false;
}

[DebuggerHidden]
IEnumerator<AmortizationScheduleItem>
IEnumerable<AmortizationScheduleItem>.GetEnumerator()
{
Program.<CalculatePayments>d__5 d;
if ((Thread.CurrentThread.ManagedThreadId ==
this.<>1__initialThreadId) && (this.<>1_state == -2))
{
this.<>1_state = 0;
d__ = this;
}
else
{
d = new Program.<CalculatePayments>d__5(0);
d.<>4__this = this.<>4__this;
}
d__principal = this.<>3__principal;
d__term = this.<>3__term;
d__interestRate = this.<>3__interestRate;
d__monthlyPayment = this.<>3__monthlyPayment;
d__startingDate = this.<>3__startingDate;
return d__;
}
```