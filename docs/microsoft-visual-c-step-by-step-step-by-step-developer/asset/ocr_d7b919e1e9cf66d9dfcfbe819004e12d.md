```
Command="{Binding Path=Reset}"/> </CommandBar> </Page.TopAppBar>
```

# 7. Build and run the application in debug mode.

The top app bar should now contain buttons for More and Reset. Each time you select More, an additional 100 rows are retrieved. If you select Reset, the existing list of customers is discarded, and the first 100 rows are retrieved again. Note that the count in the bottom app bar is updated to indicate how many rows have been retrieved each time you select More.

![](bbox=[0.2, 0.23, 0.9, 0.68])

# 8. Return to Visual Studio and stop debugging.

# Searching for data in the Customers app

The Customers app enables you to browse through customer records, but sometimes you require a bit more refinement in the ability to locate a specific customer or set of customers. Many apps implement Query By Forms (QBF) features to address this requirement. Using QBF, you enter search criteria into the fields on the page and then select a Find button to find all matching rows. The AdventureWorks web service supports QBF through the api/customers/find endpoint that you created earlier. In this section, you'll examine how to implement QBF in the Customers app.