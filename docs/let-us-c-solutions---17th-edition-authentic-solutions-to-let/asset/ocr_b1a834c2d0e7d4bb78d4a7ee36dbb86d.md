```
continue;
}
```

```
/* write all records from master file to updated file where roll no of master file < roll no of transaction file */
```

```
while (student.rollno < add_del.rollup)
{
fwrite (&student, msz, 1, uf);
fread (&student, msz, 1, mf);
}
```

```
/* copy record from transaction file to updated file where code != d (new student has to be added) */
```

```
newstudent.rollno = add_del.rollup;
strcpy (newstudent.name, add_del.name1);
fwrite (&newstudent, msz, 1, uf);
fseek (mf,-msz, SEEK_CUR);
} /* end of while loop */
```

```
/* write rest of the records from master file to updated file for which there is no matching record in transaction file */
```

```
while (fread (&student, msz, 1, mf) == 1)
fwrite (&student, msz, 1, uf);
fclose (mf);
fclose (tf);
fclose (uf);
printf ("Updated file saved\n");
return 0;
}
```

The "master.dat" and "transact.dat" file can be created using the following code. Pl. ensure that your directory is correctly set.