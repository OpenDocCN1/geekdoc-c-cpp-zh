# FIGURE 11.8 (continued)

```
printf("q to\naccept parameters shown.\n\n");
printf(" Search parameter ");
printf("Current value\n\n");
printf("("a) Low bound for stock number %4d\n",
       params.low_stock);
printf("("b) High bound for stock number %4d\n",
       params.high_stock);
printf("("c) Low bound for category %s\n",
       params.low_category);
printf("("d) High bound for category %s\n",
       params.high_category);
printf("("e) Low bound for technical description %s\n",
       params.low_tech_descript);
printf("("f) High bound for technical description %s\n",
       params.high_tech_descript);
printf("("g) Low bound for price $%7.2f\n",
       params.low_price);
printf("("h) High bound for price $%7.2f\n\n",
       params.high_price);
printf("Selection> ");
scanf(" %c", &choice);
return (choice);
}
/*
* Determines whether record prod satisfies all search parameters
*/
int
match(product_t prod, /* input - record to check */
      search_parms_t params) /* input - parameters to satisfy */
{
   return (strcmp(parms.low_category, prod.category) <= 0 &&
           strcmp(prod.category, parms.high_category) < 0 &&
           strcmp(parms.low_tech_descript, prod.tech_descript) <= 0 &&
           strcmp(prod.tech_descript, parms.high_tech_descript) < 0 &&
           params.low_price <= prod.price
           prod.price <= params.high_price);
}
```