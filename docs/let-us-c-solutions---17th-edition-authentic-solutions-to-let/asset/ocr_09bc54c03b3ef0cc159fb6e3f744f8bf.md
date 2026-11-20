```
exit(2);
}
n = 0;
while (fread (&s, sizeof(s), 1, fs) == 1)
{
emp[n] = s;
n++;
}
for (j = 0; j < n - 1; j++)
{
for (k = j + 1; k < n; k++)
{
if (isgreater (emp[j].joindate, emp[k].joindate))
{
temp = emp[j];
emp[j] = emp[k];
emp[k] = temp;
}
}
}
for (j = 0; j < n; j++)
fwrite (&emp[j], sizeof (s), 1, ft);
fclose (fs);
fclose (ft);
printf ("Records arranged in ascending order\n");
return 0;
```