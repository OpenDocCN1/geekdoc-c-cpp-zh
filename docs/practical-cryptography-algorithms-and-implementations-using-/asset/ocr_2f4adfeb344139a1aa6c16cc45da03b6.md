```
returnstr_wo_dup;
}
```

```
void PlayFair::setMatrix ()
{
string kwda = keyWithoutDuplicateAlphabet(getKey());
// Getting the key with unique characters
inti_val, j_val;
int count = 0;
// Populating the Playfair matrix with the key and
other letters
for (inti = 0; i< 5; i++) {
for (int j = 0; j < 5; j++) {
if (count == kwda.length()) break;
else {
matrix[i][j] = toupper(kwda[(5 * i) + j]);
++count;
}
}
if (count == kwda.length()) break;
}
```

```
for (inti = 0; i< 26; i++) {
charch = 65 + i;
boolalphabet_exist = false;
for (string::iterator it = kwda.begin();
it != kwda.end(); it++) {
if (ch = toupper(*it)) {
alphabet_exist = true;
}
}
```

```
if (ch = 'J') alphabet_exist = true;//since
i and j both co-exist in the same cell, we'll
only put i in the cell
bool exit = false;
if (!alphabet_exist) {
for (inti = 0; i< 5; i++) {
for (int j = 0; j < 5; j++) {
if (!isalpha(matrix[i][j])) {
matrix[i][j] = toupper(ch);
exit = true;
```