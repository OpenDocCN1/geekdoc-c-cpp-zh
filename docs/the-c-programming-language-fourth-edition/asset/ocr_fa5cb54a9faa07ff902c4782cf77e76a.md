The standard does not specify by how much capacity is increased when it is exceeded, but adding half the size is common. I used to be careful about using reser ve() when I was reading into a vector.

I was surprised to find that for essentially all of my uses, calling reser ve() did not measurably affect ptg10564057 performance.

performance. The default growth strategy worked just as well as my estimates, so I stopped trying to improve performance using reser ve(). Instead, I use it to increase predictability of reallocation delays and to prevent invalidation of pointers and iterators.

The notion of capacity allows for iterators into a vector to be valid unless a reallocation actually happens. Consider reading letters into a buffer and keeping track of word boundaries: vector<char> chars;

```
// input "buffer" for characters

constexpr int max = 20000;

chars.reser ve(max);

vector<char*> words; // pointers to start of words

bool in_word = false;

for (char c; cin.get(c)) {

if (isalpha(c)) {

if (!in_word) {

// found beginning of word

in_word = true;
```