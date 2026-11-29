![](bbox=[0.2, 0.09, 0.9, 0.3])

Figure 3.1 Typical architecture of ADONET 2.0.

![](bbox=[0.2, 0.36, 0.9, 0.57])

Figure 3.2 Another architecture of ADONET 2.0.

Provider such as SELECT, INSERT, UPDATE, and DELETE are made by using the DataAdapter via its own four different methods: SelectCommand, InsertCommand, UpdateCommand, and DeleteCommand, respectively. The Connection object is only used to set a connection between your data source and your applications The DataReader object is not used for this architecture. As you will see from the sample project in the following chapters, to execute the different methods under the DataAdapter to perform the data query is exactly to call the Command object with different parameters.

Another ADONET architecture is shown in Figure 3.2. In this architecture, the data tables are not embedded into the DataSet but treated as independent data tables, and each table can be considered as an individual DataTable object. The data transactions between the Data Provider and the Data Table are realized by executing the different methods of the Command object with the associated parameters. The ExecuteReader() method of the Command object is called when a data query is made from the data source, which is equivalent to executing an SQL SELECT statement, and the returned data should be stored to the DataReader object. When performing other data accessing operations such as INSERT, UPDATE, or DELETE, the ExecuteNonQuery() method of the