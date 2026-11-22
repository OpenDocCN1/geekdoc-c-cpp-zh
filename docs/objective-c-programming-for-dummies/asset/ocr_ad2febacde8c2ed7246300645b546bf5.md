```
while (n < 4) { //** now 4
// aTransaction = [Transaction new];
aTransaction = [CreditCardTransaction new];
// [aTransaction createTransaction:in100 ofType:charge];
[aTransaction createTransaction:n*100
forBudget:europeBudget];
[transactions addObject:aTransaction];
aTransaction = [CreditCardTransaction new];
[aTransaction createTransaction:n*100
forBudget:englandBudget];
[transactions addObject:aTransaction];
n++;
}
//do {
// aTransaction = [Transaction new];
// [aTransaction createTransaction:in100 ofType:charge];
// [transactions addObject:aTransaction];
// n++;
// } while (n < 3);
//Budget *europeBudget = [Budget new];
//[europeBudget createBudget:1000.00
withExchangeRate:1.2500];
for (Transaction* aTransaction in transactions) {
//switch ([aTransaction returnType]) {
// case cash:
// europeBudget spendDollars:[aTransaction
returnAmount];
// break;
// case charge:
// europeBudget chargeForeignCurrency:[aTransaction
returnAmount];
// break;
// default:
// break;
}
[aTransaction spend];
}
//Budget *englandBudget = [Budget new];
//[englandBudget createBudget:2000.00
withExchangeRate:1.5000];
//[englandBudget spendDollars:[englandDollarTransaction];
//[englandBudget chargeForeignCurrency:numberFound];
return 0;
}
```