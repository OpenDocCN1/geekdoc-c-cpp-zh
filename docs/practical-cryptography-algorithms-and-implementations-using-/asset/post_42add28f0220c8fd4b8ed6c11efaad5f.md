
### 2.2.2 Implementation

```cpp
#include <iostream>
#include <vector>
#include <string>
#include <stdlib.h>
using namespace std;

typedef vector<char> CharVec;
CharVec Plain;
CharVec Cipher;
```

```cpp
void PutCharInVec()
{
cout << " Plain: " << endl;
for(int i = 0; i < 26; i++)
{
Plain.push_back(i+97); //Assigning the plain characters in Vector
}

for(int i = 0; i < 26; i++)
{
cout << Plain[i] << "\t" ;
}
cout << endl;
//Assigning the random characters in Vector to use as key
cout << " Cipher: " << endl;
bool exist;
int num;

for(int i = 0; i < 26; i++)
{
// Generating unique random numbers as keys
while (exist) {
exist = false;
num = rand() % 26 + 1;
for (vector<char>::iterator it = Cipher.begin(); it != Cipher.end(); it++) {
if ((*it) == num) {
exist = true;
break;
}
}
}
Cipher.push_back(((i + num) % 26) + 65);
}

for(int i = 0; i < 26; i++) {
cout << Cipher[i] << "\t" ;
}
cout << endl;
}
```

```cpp
char Monoalphabetic (char c)
{
//Encryption
if (c != toupper(c)) {
for (int i = 0; i < 26; i++) {
if (Plain[i] == c) {
return Cipher[i];
}
}
}
//Decryption
else {
for (int i = 0; i < 26; i++) {
if (Cipher[i] == c) {
return Plain[i];
}
}
}
return 0;
}

int main ()
{
string input, output;

PutCharInVec();
int choice = 0;
while (choice != 2) {
cout << endl << "Press 1: Encryption/Decryption; Press 2: quit: " ;

try {
cin >> choice;
cin.ignore();
if (choice != 1 && choice != 2) throw "Incorrect Choice";
}
catch (const char* chc) {
cerr << "INCORRECT CHOICE !!!!" << endl;
return 1;
}

if (choice == 1) {
try {
cout << endl << "NOTE: Put LOWER CASE letters for encryption and" << endl;
cout << "UPPER CASE letters for decryption" << endl;
cout << endl << "Enter ciphertext (only alphabets) and press enter to continue. ";
getline(cin, input);

for (int i = 0; i < input.size(); i++) {
if ( (!((input[i] >= 'a' && input[i] <= 'z')) && (!((input[i] >= 'A' && input[i] <= 'Z')))) throw "Incorrect string";
}
}
catch (const char* str) {
cerr << "YOUR STRING MAY HAVE DIGITS OR SPECIAL SYMBOLS !!!" << endl;
cerr << "PLEASE PUT ONLY ALPHABETS !!! " << endl;
return 1;
}

for(unsigned int x = 0; x < input.length(); x++) {
output += Monoalphabetic(input[x]);
cout << output << endl;
output.clear();
}

return 0;
}
}
```

### 2.2.3 Limitations

Despite its advantages, the random key for each letter in monoalphabetic substitution has some downsides too. It is very difficult to remember the order of the letters in the key, and therefore, it takes a lot of time and effort to encipher or decipher the text manually.

On the other hand, monoalphabetic substitution is vulnerable to frequency analysis because it does not change the relative letter frequencies. As human language is not random, so frequencies of different letters are different in the regular text (e.g., e and t are most frequent; the, and, a, and an are very common). The frequency distribution of each letter in the ciphertext can be calculated by using the statistical analyzer. Then, the distribution result is compared to the standard letter frequency statistics to make assumptions at possible letter replacements. Sometimes backtracking is necessary to confirm the assumptions.

To improve the security of monoalphabetic cipher, multiple ciphertext letters need to be mapped with each corresponding plaintext letter. This technique is called polyalphabetic cipher, and it will be described later in the chapter.

## 2.3 Playfair Cipher

As seen in the previous section, not even a large number of keys in a monoalphabetic cipher provides the desired security. To improve the security, one approach is to use the digraph substitution cipher, where multiple letters are encrypted at a time. The Playfair cipher was the earliest practical digraph substitution cipher. The technique was invented by Charles Wheatstone in 1854. However, it was named after his friend Lord Playfair, who promoted the use of this cipher. Playfair was massively used by British forces in the Second Boer War and World War I. It was also used by the Australians for tactical purposes during World War II.

Playfair actually encrypts digraphs or pairs of letters rather than single letters like the plain substitution cipher (e.g., Caesar cipher). It is equivalent to a monoalphabetic cipher with a set of 25 × 25 = 625 characters (i.e., for each possible pair) for the English language. Therefore, security is significantly improved over the simple monoalphabetic cipher.

### 2.3.1 Algorithm

- Step 0: Select the character key. The maximum size of the key is 25, and it can only be letters.
- Step 1: Identify double letters in the key and count them as one.

Table 2.3 Sample Playfair Matrix for Key Simple

| S | I/J | M | P | L |
|---|---|---|---|---|
| E | A | B | C | D |
| F | G | H | K | N |
| O | Q | R | T | U |
| V | W | X | Y | Z |

Step 2: Set the 5 x 5 matrix by filling the first positions with the key. Fill the rest of the matrix with other letters. I and J will be placed in the same cell as shown in Table 2.3.

Step 3: Identify double letters in the plaintext and replace the duplicate letter with x (e.g., killer will become kilxer).

Step 4: Plaintext is encrypted in pairs, two letters at a time. If the plaintext has an odd number of characters, append an x to the end to make it even.

Step 5: For encryption: (1) If both letters fall in the same row, substitute each with the letter to its right in a circular pattern. (2) If both letters fall in the same column, substitute each with the letter below it in a circular pattern. (3) Otherwise, each letter is substituted by the letter of the same row, but in the column of the other letter of the pair.

Step 6: For deciphering, reverse the procedure in step 5, step 4, and finally, step 3, respectively.

### 2.3.2 Implementation

```cpp
#include <iostream>
#include <string>
#include <vector>
using namespace std;
class PlayFair
{
public:
PlayFair ();
~PlayFair () {}
void setKey (string k) {key = k;}
string getKey () {return key;}

string keyWithoutDuplicateAlphabet (string k);
string encrypt (string str);
string decrypt (string str);

void setMatrix ();
void showMatrix ();

int findRow (char ch);
int findCol (char ch);

char findLetter (int x_val, int y_val);

private:

char matrix[5][5];
string key;
};

PlayFair::PlayFair ()
{
// Initializing the playfair matrix
for (int i = 0; i < 5; i++)
for (int j = 0; j < 5; j++)
matrix[i][j] = 0;
}

string PlayFair::keyWithoutDuplicateAlphabet (string k)
{
string str_wo_dup;//string without duplicate alphabets

for (string::iterator it = k.begin(); it != k.end();
it++)
{
bool alphabet_exist = false;
for (string::iterator it1 = str_wo_dup.begin();
it1 != str_wo_dup.end(); it1++)
{
if (*it1 == *it)
{
alphabet_exist = true;
}
}
}
if (!alphabet_exist) {
str_wo_dup.push_back(*it);
}
}
return str_wo_dup;
}
```

```cpp
void PlayFair::setMatrix ()
{
string kwda = keyWithoutDuplicateAlphabet(getKey());
// Getting the key with unique characters
int i_val, j_val;
int count = 0;
// Populating the Playfair matrix with the key and other letters
for (int i = 0; i < 5; i++) {
for (int j = 0; j < 5; j++) {
if (count == kwda.length()) break;
else {
matrix[i][j] = toupper(kwda[(5 * i) + j]);
++count;
}
}
if (count == kwda.length()) break;
}

for (int i = 0; i < 26; i++) {
char ch = 65 + i;
bool alphabet_exist = false;
for (string::iterator it = kwda.begin();
it != kwda.end(); it++) {
if (ch == toupper(*it)) {
alphabet_exist = true;
}
}
}

if (ch == 'J') alphabet_exist = true;//since i and j both co-exist in the same cell, we'll only put i in the cell
bool exit = false;
if (!alphabet_exist) {
for (int i = 0; i < 5; i++) {
for (int j = 0; j < 5; j++) {
if (!isalpha(matrix[i][j])) {
matrix[i][j] = toupper(ch);
exit = true;
}
}
if (exit == true) break;
}
if (exit == true) break;
}
}
}
```

```cpp
void PlayFair::showMatrix()
{
for (int i = 0; i < 5; i++) {
for (int j = 0; j < 5; j++) {
if (matrix[i][j] != 'I') cout << matrix[i][j] << "\t";
else cout << "\tI/J" << "\t";
}
}
cout << endl;
}
cout << endl;
}
```

```cpp
int PlayFair::findRow (char ch)
{
//Finding the specific row for a character
if (ch == 'J') ch = 'I';
for (int i = 0; i < 5; i++) {
for (int j = 0; j < 5; j++) {
if (matrix[i][j] == toupper(ch)) {return i;}
}
}
return -1; //If not found
}
```

```cpp
int PlayFair::findCol (char ch)
{
//Finding the specific row for a character
if (ch == 'J') ch = 'I';
for (int i = 0; i < 5; i++) {
for (int j = 0; j < 5; j++) {
if (matrix[i][j] == toupper(ch)) {return j;}
}
}
return -1; //If not found
}
```
