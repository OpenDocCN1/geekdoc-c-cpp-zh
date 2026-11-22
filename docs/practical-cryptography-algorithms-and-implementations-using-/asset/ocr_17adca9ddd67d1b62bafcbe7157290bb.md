```
if (isalpha(*it))
output += transpos_de(*it);
else
    output += 32;
}
cout<< output <<endl;
}
```

```
int main()
{
    Enigma enigma;
    enigma.manage_rotors ();//Creating the rotors and
    populate them with character pairs
    enigma.display_rotors (); //Show the rotor pairs
    enigma.encrypt (); //Encryption
    enigma.decrypt (); //Decryption
    return 0;
}
```

# 3.6 Limitations

The technique used in the rotor machine was very strong if used correctly and securely. However, the German messages encrypted with the rotor machine Enigma were deciphered by the Allies during World War II. It has been claimed that as a result of this cryptanalysis, World War II was shortened by 2 years. Using a reasonably small range of probable initial permutations, Polish mathematician and cryptologist Marian Rejewski was able to find the possible message keys. What he assumed, and later on discovered to be true, was that most of the time the German operators would choose very simple message keys, like AAA or XYZ or ABC. So, he expected that if he made lists of all the possible message keys, many simple keys would appear. Then that list could be used to find the key. His technique was proven to be correct when he managed to break a lot of ciphertext within a very short time.

# Reference

+   1. Karl de Leeuw. The Dutch invention of the rotor machine, 1915–1923. Cryptologia, 27(1), 73–94, 2003.