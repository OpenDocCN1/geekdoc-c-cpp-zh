

### 2.2.2 实现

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

### 2.2.3 局限性

尽管单表代换密码有其优势，但每个字母的随机密钥也有一些缺点。很难记住密钥中字母的顺序，因此，手动加密或解密文本需要花费大量时间和精力。

另一方面，单表代换密码容易受到频率分析攻击，因为它不改变相对字母频率。由于人类语言并非随机，因此在常规文本中不同字母的频率各不相同（例如，e 和 t 出现频率最高；the、and、a 和 an 非常常见）。可以使用统计分析器计算密文中每个字母的频率分布。然后，将分布结果与标准字母频率统计进行比较，以对可能的字母替换做出假设。有时需要回溯来确认这些假设。

为了提高单表代换密码的安全性，需要将多个密文字母与每个对应的明文字母进行映射。这种技术称为多表代换密码，将在本章后面部分进行描述。

## 2.3 Playfair 密码

如前一节所示，即使单表代换密码拥有大量密钥，也无法提供所需的安全性。为了提高安全性，一种方法是使用双字母代换密码，一次加密多个字母。Playfair 密码是最早的实用双字母代换密码。该技术由 Charles Wheatstone 于 1854 年发明。然而，它以他的朋友 Lord Playfair 的名字命名，后者推广了这种密码的使用。Playfair 密码在第二次布尔战争和第一次世界大战期间被英军大规模使用，二战期间也被澳大利亚军队用于战术目的。

Playfair 实际上加密的是双字母或字母对，而不是像简单代换密码（例如，凯撒密码）那样加密单个字母。对于英语而言，它相当于一个包含 25 × 25 = 625 个字符（即每个可能的字母对）的单表代换密码。因此，与简单的单表代换密码相比，安全性得到了显著提高。

### 2.3.1 算法

- 步骤 0：选择字符密钥。密钥的最大大小为 25，且只能是字母。
- 步骤 1：识别密钥中的重复字母，并将其计为一个。

表 2.3 密钥为 Simple 的 Playfair 矩阵示例

| S | I/J | M | P | L |
|---|---|---|---|---|
| E | A | B | C | D |
| F | G | H | K | N |
| O | Q | R | T | U |
| V | W | X | Y | Z |

步骤 2：使用密钥填充矩阵的首位来设置 5 × 5 矩阵。用其他字母填充矩阵的其余部分。I 和 J 将放在同一个单元格中，如表 2.3 所示。

步骤 3：识别明文中的重复字母，并将重复字母替换为 x（例如，killer 将变成 kilxer）。

步骤 4：明文按对进行加密，每次两个字母。如果明文字符数为奇数，则在末尾追加一个 x 使其变为偶数。

步骤 5：加密时：（1）如果两个字母都在同一行，则将每个字母替换为其右侧的字母（循环模式）。（2）如果两个字母都在同一列，则将每个字母替换为其下方的字母（循环模式）。（3）否则，每个字母由同一行但位于另一个字母所在列的字母替换。

步骤 6：解密时，分别逆转步骤 5、步骤 4 和最后的步骤 3 的过程。

### 2.3.2 实现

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

