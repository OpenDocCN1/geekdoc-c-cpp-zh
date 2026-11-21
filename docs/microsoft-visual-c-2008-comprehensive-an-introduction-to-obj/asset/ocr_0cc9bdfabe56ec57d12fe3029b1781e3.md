6. Save and execute the project. Click the Button on the Form. The output appears as in Figure 14-46. The year and price for each of the 10 cars in the table is displayed. Each car is grouped with others of the same make, and each group is preceded by a heading that shows the make.

![](bbox=[0.63, 0.1, 0.96, 0.41])

7. In Figure 14-46, the order in which cars are listed in each group is inconsistent. For example, the Chevrolets are listed from oldest to newest but the Cadillacs are listed from newest to oldest. To consistently display the cars in each group in order from newest to oldest, insert an orderby clause in the LINQ query as follows:

```
var cars =
    from c in this.honestRalphsUsedCarsDataSet.tblCars
    orderby c.ModelYear descending
    group by c.Make;
```

8. Save the project and execute it again. When you click the Button, the output appears as shown in Figure 14-47. The cars are listed in order by model year within each group.

![](bbox=[0.66, 0.59, 0.98, 0.92])