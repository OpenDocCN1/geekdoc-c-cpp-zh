# FIGURE 6.13 (continued)

```
if (next_hdd > heat_deg_days) {
    heat_deg_days = next_hdd;
    coldest_mon = ct;
}
++ct;
status = fscanf(hdd_file, "%d", &next_hdd);
}
fclose(hdd_file);

/* Get corresponding average daily solar insolation from other file */
solar_file = fopen("solar.txt", "r");
solar_insol = nth_item(solar_file, coldest_mon);
fclose(solar_file);

/* Get from user specifics of this house */
printf("What is the approximate heating requirement (BTU / ");
printf("degree day ft^2)?\nof this type of construction?\n> ");
scanf("%d", &heating_req);
printf("What percent of solar insolation will be converted ");
printf("to usable heat?\n> ");
scanf("%d", &efficiency);
printf("What is the floor space (ft^2)?\n> ");
scanf("%lf", &floor_space);

/* Project collecting area needed */
heat_loss = heating_req * floor_space * heat_deg_days;
energy_rsrc = efficiency * 0.01 * solar_insol *
days_in_month(coldest_mon);
collect_area = (int)(heat_loss / energy_rsrc + 0.5);

/* Display results */
printf("\nTo replace heat loss of %.0f BTU in the ", heat_loss);
printf("coldest month (month %d)\nwith available ", coldest_mon);
printf("solar insolation of %d BTU / ft^2 / day,", solar_insol);
printf(" and an\nefficiency of %d percent,", efficiency);
printf(" use a solar collecting area of %d", collect_area);
printf(" ft^2.\n");

return (0);
}
```