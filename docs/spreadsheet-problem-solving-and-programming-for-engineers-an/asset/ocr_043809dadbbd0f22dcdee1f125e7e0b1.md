```
Soln(i, 6) = dy(i)
Soln(i, 7) = dvx(i)
Soln(i, 8) = dvy(i)
Next i
For I = 0 To imax
For j = 0 To 8
Range("SolnOrigin").offset(i, j).Value = Soln(i, j)
Next j
Next i
End Sub
```

First, any previous solution is cleared out. Then, a two-dimensional Soln array is ReDim'd to the number of rows in this particular solution, and the values from the individual arrays are transferred to the Soln array. This step is not mandatory, but it creates compact code for the actual transfer. This is accomplished with nested For loops, the outer loop iterating the row index from 0 to imax, and the inner loop iterating the column index from 0 to 8.

Based on data in the Results table in Excel, there is a chart of the solution trajectory, y versus x. This chart is based on the entire Solution range of 1,000 steps, but it will only display the part filled by the transfer from VBA. The empty chart, named Trajectory, is shown in Figure 12.48. The horizontal and vertical scales will adjust automatically to the solution presented.

![](bbox=[0.146, 0.51, 0.853, 0.85])

FIGURE 12.48 Trajectory chart based on empty data.