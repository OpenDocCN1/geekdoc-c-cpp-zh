

```
Dim stringVal As String = "1234"
Dim intVal As Integer
intVal = Integer.Parse(stringVal)
```

```
private const int CompanyTaxNumber = 123456;
```

```
Private Const CompanyTaxNumber As Integer = 123456
```

```
public double CalculatePaycheck(double gross, double commission,
double deductions)
{
    double paycheck = gross; //define paycheck as gross pay
    paycheck += commission; //add commission
    paycheck -= deductions; //subtract deductions

    return paycheck;
}
```

```
Public Function CalculatePaycheck(ByVal gross As Double, _
ByVal commission As Double, ByVal deductions As Double)

Dim paycheck As Double = gross 'define paycheck as gross pay
paycheck += commission 'add commission
paycheck -= deductions 'subtract deductions

Return paycheck
End Function
```

```
double accruedVacation = DateTime.Today.DayOfYear * AccrualRate;
```

```
Dim accruedVacation as Double = DateTime.Today.DayOfYear * AccrualRate
```

```
bool check = accruedVacation > vacationTakenToDate;
```

```
Dim check As Boolean = accruedVacation > vacationTakenToDate
```

```
string fullName = firstName + " " + lastName;
```

```
Dim fullName as String = firstName & " " & lastName
```

```csharp
public bool CanApproveVacationRequest(int daysRequested, int daysTaken,
int daysAllowed, int daysAccruedToDate)
{
//rule: employee can take vacation if it is accrued and not used
if ((daysRequested < daysAllowed) && (daysTaken < daysAllowed))
{
if ((daysTaken + daysRequested) < daysAccruedToDate)
{
return true;
} else {
return false;
}
} else {
return false;
}
}
```
```

```
Public Function CanApproveVacationRequest(ByVal daysRequested As Integer,
ByVal daysTaken As Integer, ByVal daysAllowed As Integer,
ByVal daysAccruedToDate As Integer) As Boolean

'rule: employee can take vacation if it is accrued and not used
If daysRequested < daysAllowed And daysTaken < daysAllowed Then
If (daysTaken + daysRequested) < daysAccruedToDate Then
Return True
Else
Return False
End If
Else
Return False
End If
End Function
```

```csharp
private void CalculateAdditionalCompensation()
{
    switch (this.Status)
    {
        case EmploymentStatus.Contract:
            //code for contract employees
            break;
        case EmploymentStatus.Hourly:
            //code for hourly employees
            break;
        case EmploymentStatus.Salaried:
            //code for salaried employees
            break;
        case EmploymentStatus.SalariedCommissioned:
            //code for commissioned employees
            break;
        case EmploymentStatus.Other:
            //code for other employees
            break;
        default:
            //code that runs if bad status was set
            break;
    }
}
```
```

```
Private Sub CalculateAdditionalCompensation()

Select Case Me.Status
Case EmploymentStatus.Contract
'code for contract employees

Case EmploymentStatus.Hourly
'code for hourly employees

Case EmploymentStatus.Salaried
'code for salaried employees

Case EmploymentStatus.SalariedCommissioned
'code for commissioned employees

Case EmploymentStatus.Other
'code for other employees

Case Else
'code that runs if bad status was set

End Select

End Sub
```

```
for (int i = 0; i < numDirectReports; i++)
{
    //update employee based on num of direct report
}
```

```
For i As Integer = 1 To numDirectReports
'update employee based on num of direct reports
Next
```

```
foreach (Employee emp in DirectReports)
{
    //execute code based on each direct report
    // using the item as in emp.Name
}
```

```
For Each emp As Employee In DirectReports
    'execute code based on each direct report
    ' using the item as in emp.Name
Next
```

```
do
{
    //get next project and calculate commission
    projectCommission = GetNextProjectCommission(empId);
    calculatedCommission += projectCommission;
    if (projectCommission == 0)
        break;
} while (calculatedCommission < MaxMonthlyCommission);
```

```
Do
'get next project and calculate commission
projectCommission = GetNextProjectCommission(empId)
calculatedCommission += projectCommission
If projectCommission = 0 Then Exit Do
Loop While calculatedCommission < MaxMonthlyCommission
```

```
short[] salesRegionCodes = new short[numRegions];
```

```
Dim salesRegionCodes(numRegions) As Short
```

```
for (int i = 0; i < salesRegionCodes.GetUpperBound(0); i++)
{
    short code = salesRegionCodes[i];
    //additional processing ...
}
```

```
For i = 0 To salesRegionCodes.GetUpperBound(0)

    Dim code As Short = salesRegionCodes(i)
    'additional processing ...

Next
```

```
double[] salesFigures = new double[] {12345.98, 236789.86, 67854.12};
```

```
Dim salesFigures() As Double = {12345.98, 236789.86, 67854.12}
```

```
double[,] salesByRegion = new double[6, 5];
```

```
Dim salesByRegion(6, 5) As Double
```

```
ArrayList salesFigures = new ArrayList();

salesFigures.Add(12345.67);
salesFigures.Add(3424.97);
salesFigures.Add("None");

for (int i = 0; i < salesFigures.Count; i++)
{
    object figure = salesFigures[i];
    //process figures ...
}
```

```
Dim salesFigures As New ArrayList()

salesFigures.Add(12345.67)
salesFigures.Add(3424.97)
salesFigures.Add("None")

For i As Integer = 0 To salesFigures.Count - 1
Dim figure As Object = salesFigures(i)
'process sales figure data ...
Next
```

```
List<double> salesFigures = new List<double>();
```

```
Dim salesFigures As New List(Of Double)
```

```
var q1Months = Tuple.Create("Jan", "Feb", "Mar");
string month1 = q1Months.Item1;
```

```
Dim q1Months = Tuple.Create("Jan", "Feb", "Mar")
Dim month1 As String = q1Months.Item1
```

```
Tuple<int, string, int, string, int, string> q1MonthNumAndName =
Tuple.Create(1, "Jan", 2, "Feb", 3, "Mar");
```

```vb.net
Dim q1MonthNumAndName As Tuple(Of Integer, String, Integer, String,
                                       Integer, String) =
Tuple.Create(1, "Jan", 2, "Feb", 3, "Mar")
```
```

```
[System.Diagnostics.Conditional("DEBUG")]
public void EmployeeCalculationsTestMethod()
{
//code that compiles in the debug version of the assembly
}
```

```
<Conditional("DEBUG")> Public Sub EmployeeCalculationsTestMethod()
'code that compiles in the debug version of the assembly
End Sub
```

```
try
{
   averageSales = salesToDate / avgRate;
}
catch (System.DivideByZeroException e)
{
   //handle the exception ...
   // if rethrowing use: throw;
}
```

```
Try
averageSales = salesToDate / avgRate
Catch ex As System.DivideByZeroException
'handle the exception ...
' if rethrowing use: Throw
End Try
```

```
public event EventHandler EmployeeUpdatedEvent;
```

```
Public Event EmployeeUpdatedEvent As EventHandler
```

```csharp
public class EmployeeUpdatedEventArgs : EventArgs
{
    public EmployeeUpdatedEventArgs(string id)
    {
        _id = id;
    }

    private string _id;
    public string EmployeeId
    {
        get { return _id; }
    }
}
```
```

```
Public Class EmployeeUpdatedEventArgs
    Inherits EventArgs

    Public Sub New(ByVal id As String)
        _id = id
    End Sub

    Private _id As String
    Public ReadOnly Property EmployeeId() As String
        Get
            Return _id
        End Get
    End Property

End Class
```

```
public event EventHandler<EmployeeUpdatedEventArgs> EmployeeUpdatedCustomEvent;
```

```
Public Event EmployeeUpdatedCustomEvent As _
EventHandler(Of EmployeeUpdatedEventArgs)
```

```
public void UpdateEmployee()
{
    //do work to update employee ...

    //raise event to notify subscribers of the update
    EmployeeUpdatedCustomEvent(this, new EmployeeUpdatedEventArgs(this.Id));
}
```

