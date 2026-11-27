```
infile.getch();
while (!infile.fail()) {
{
transform(ch);
outfile << transform(ch);
outfile.put(ch);
}
}
infile.close();
outfile.close();
}
// The subclass simply overrides the virtual
// transformation function.
class SimpleEncryption : public Encryption
{
public:
char transform(char ch)
{
return ch + 1;
}
};
SimpleEncryption se(*inFileName, char *outFileName)
{
Encryption(inFileName, outFileName);
}
}
}
int main()
{
char infileName[80], outfileName[80];
cout << "Enter name of file to encrypt: ";
cin >> infileName;
cout << "Enter name of file to receive "
cout << "encrypted text: ";
cin >> outfileName;
SimpleEncryption obfuscate(inFileName, outFileName);
obfuscate.encrypt();
return 0;
}
```

# 15.6 Tying It All Together: Let's Move It

Video game programmers often have to maintain a collection of figures that are simultaneously moving in various directions on the screen. In this section, we will develop a program of this kind. We will maintain a collection of geometric shapes and simultaneously animate them on the screen. We will allow the user to access the screen and manage the time they are peculiar to Microsoft Windows, but the principles used are very general and are applicable to all operating systems. We begin with a class that represents a shape that is able to move in any of eight different