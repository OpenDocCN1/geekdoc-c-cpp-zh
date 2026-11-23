Write a function obenglobish that takes an English word and returns its Obenglobish equivalent, using the translation rule given above. For example, if you used your function with the main program

```
int main() {
   while (true) {
      string word = getline("Enter a word: ");
      if (word == "") break;
      string trans = obenglobish(word);
      cout << "word << " -> " << trans << endl;
   }
   return 0;
}
```

you should be able to generate the following sample run:

![](bbox=[0.23, 0.37, 0.64, 0.535])

17. If you played around with codes and ciphers as a child, the odds are good that you at some point used a cyclic cipher—which is often called a Caesar cipher because the Roman historian Suetonius records that Julius Caesar used this technique—in which you replace each letter in the original message by the letter that appears a fixed distance ahead in the alphabet. As an example, suppose that you wanted to encode a message by shifting every letter ahead three places. In this cipher, each A becomes D, B becomes E, and so on. If you reach the end of the alphabet, the process cycles around to the beginning, so that X becomes A, Y becomes B, and Z becomes C.

To implement a Caesar cipher, you should first define a function

```
string encodeCaesarCipher(string str, int shift);
```

that returns a new string formed by shifting every letter in str forward the number of letters indicated by shift, cycling back to the beginning of the