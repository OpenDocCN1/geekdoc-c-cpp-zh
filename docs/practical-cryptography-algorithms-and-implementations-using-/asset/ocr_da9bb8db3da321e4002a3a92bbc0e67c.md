```
return 1;

if (choice == 1) {
try {
cout<<endl<< "NOTE: Put LOWER CASE letters for
encryption and" <<endl;
cout<< "UPPER CASE letters for decryption" <<endl;
cout<<endl<< "Enter cipertext (only alphabets) and
press enter to continue. ";
getline(cin, input);

for (inti = 0; i<input.size(); i++) {
if ( (!((input[i] > = 'a' && input[i] < = 'z')) &&
(!((input[i] > = 'A' && input[i] < = 'Z')))) throw
"Incorrect string";
}
}
catch (const char* str) {
cerr<< "YOUR STRING MAY HAVE DIGITS OR SPECIAL SYMBOLS
!!!" <<endl;
cerr<< "PLEASE PUT ONLY ALPHABETS !!! " <<endl;
return 1;
}

for(unsigned int x = 0; x <input.length(); x++) {
output + = Monoalphabetic(input[x]);
cout<< output <<endl;
output.clear();
}

return 0;
}
```

# 2.2.3 Limitations

Despite its advantages, the random key for each letter in monoalphabetic substitution has some downsides too. It is very difficult to remember the order of the letters in the key, and therefore, it takes a lot of time and effort to encipher or decipher the text manually.

On the other hand, monoalphabetic substitution is vulnerable to frequency analysis because it does not change the relative