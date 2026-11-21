# DISPLAY 8.3 Robust Input Function (part 2 of 2)

```
int main( )
{
    using namespace std;
    int input_number;
    get_int(input_number);
    cout << "Final value read in = " <<input_number<<endl;
    return 0;
}
```

```
//Uses iostream and read_and_clean:
void get_int(int& input_number)
{
    using namespace std;
    char ans;
    do
    {
        cout << "Enter input number: ";
        read_and_clean(input_number);
        cout << "You entered " <<input_number
             << " Is that correct? (yes/no): ";
        cin >> ans;
        new_line();
    } while ((ans != 'y') && (ans != 'Y'));
}
```

```
//Uses iostream, cstdlib, and cctype:
void read_and_clean(int& n)
<The rest of the definition of read_and_clean is given in Display 8.2>
//Uses iostream:
void new_line( )
<The rest of the definition of new_line is given in Display 8.2>
```

# Sample Dialogue

```
Enter input number: 557
You entered 57 Is that correct? (yes/no): no
Enter input number: $77*5xa
You entered 775 Is that correct? (yes/no): no
Enter input number: 77
You entered 77 Is that correct? (yes/no): no
Enter input number: $75
You entered 75 Is that correct? (yes/no): yes
Final value read in = 75
```