«control class»
Estimate Funds for Week Class
+ <<static>> compute ( ) : void

«boundary class»
Estimate Funds Report Class
+ <<static>> printReport ( ) : void

«entity class»
Investment Class
– investmentName : string
– expectedAnnualReturn : float
– expectedAnnualReturnUpdated : string
+ getInvestmentName ( ) : string
+ setInvestmentName ( n : string ) : void
+ getExpectedAnnualReturn ( ) : float
+ setExpectedAnnualReturn ( r : float ) : void
+ getExpectedAnnualReturnUpdated ( ) : string
+ setExpectedAnnualReturnUpdated ( d : string ) : void
+ totalWeeklyReturnOnInvestment ( ) : float
+ find ( investmentId : string ) : Boolean
+ read ( fileName : RandomAccessFile ) : void
+ write ( fileName : RandomAccessFile ) : void
+ save ( ) : void
+ print ( ) : void
+ printAll ( ) : void
+ obtainNewData ( ) : void
+ performDeletion ( ) : void
+ readInvestmentData ( ) : void
+ updateInvestmentName ( ) : void
+ updateExpectedReturn ( ) : void

«boundary class»
Investments Report Class
+ <<static>> printReport ( ) : void