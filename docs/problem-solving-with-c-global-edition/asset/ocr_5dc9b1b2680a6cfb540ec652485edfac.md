# DISPLAY 6.6 Formatting Output (part 2 of 2)

```
// Uses iostream, fstream, and iomanip:
void make_neat(ifstream& messy_file, ostream& neat_file,
int number_after_decimalpoint, int field_width)
{
    neat_file.setf(ios::fixed);
    neat_file.setf(ios::showpoint);
    neat_file.setf(ios::showpos);
    neat_file.precision(number_after_decimalpoint);
    cout.setf(ios::fixed);
    cout.setf(ios::showpoint);
    cout.setf(ios::showpos);
    cout.precision(number_after_decimalpoint);
    double next;
    while (messy_file >> next)
    {
        cout << setw(field_width) << next << endl;
        neat_file << setw(field_width) << next << endl;
    }
}
```

rawdata.dat
(Not changed by program.)

10.37   -8.98897
2.313   -8.950 15.0
7.33333 92.8765
-1.237568432e2

neat.dat
(After program is run.)

+10.37000
-9.89897
+2.31300
-8.95000
+15.00000
+7.33333
+92.87650
-123.75684

Screen Output

+10.37000
-9.89897
+2.31300
-8.95000
+15.00000
+7.33333
+92.87650
-123.75684

End of program.