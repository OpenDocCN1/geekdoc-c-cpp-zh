General form, MODIFY statement with the KEY= option:

```
MODIFY SAS-data-set KEY=index-name;
```

where
SAS-data-set
is the master data set, or the data set that you want to update.
index-name
is the name of the simple or composite index that you are using to locate observations.

Updating with an index is different from updating using a BY statement. When you use the MODIFY statement with the KEY= option to name an index,

+   - you must explicitly specify the update that you want to occur. No automatic overlay of non-missing values in the transaction data set occurs as it does with the MODIFY/ BY method.
+   - each observation in the transaction data set must have a matching observation in the master data set. If you have multiple observations in the transaction data set for one master observation, only the first observation in the transaction data set is applied. The other observations generate run time errors and terminate the DATA step (unless you use the UNIQUE option, which is discussed later in this chapter).

# Example

Suppose that airline cargo weights for 1999 are stored in the master data set Cargo99, which has a composite index named FlightDte on the variables FlightID and Date. Some of the data is incorrect and the data set needs to be updated. The correct cargo data is stored in the transaction data set Newcgnum.

In the program below, the KEY= option specifies the FlightDte index. When a matching observation is found in Cargo99, three variables (CapCargo, CargoWgt, and CargoRev) are updated.

> Note: If you choose to run this example, you must copy the data set Cargo99 from the Sasuser library to the Work library.

```
proc print data=cargo99(obs=5);
run;
```

```
data cargo99;
   set sasuser.newcgnum (rename =
      (carcargo = newCapCargo
      cargowgt = newCargoWgt
      cargorev = newCargoRev));
   modify cargo99 key=flightdte;
   capcargo = newcapcargo;
   cargowgt = newcargowgt;
   cargorev = newcargorev;
run;
```

```
proc print data=cargo99(obs=5);
run;
```

The output below shows the first five observations of the SAS data set Cargo99 before it was modified by Newcgnum.