# Modifying sequence algorithms (continued)

| Signature | Description |
| :--- | :--- |
| p=replace_copy(b,e,out,f,v2) | Copy [b:e) to [out:p), replacing elements *q in [b:e) for which f(*q) with v2. |
| p=remove(b,e,v) | Move elements *q in [b:e) so that [b:p) becomes the elements for which !(*q==v). |
| p=remove(b,e,v,f) | Move elements *q in [b:e) so that [b:p) becomes the elements for which !f(*q). |
| p=remove_copy(b,e,out,v) | Copy elements from [b:e) for which !(*q==v) to [out:p). |
| p=remove_copy_if(b,e,out,f) | Copy elements from [b:e) for which !f(*q) to [out:p). |
| reverse(b,e) | Reverse the order of elements in [b:e). |
| p=reverse_copy(b,e,out) | Copy [b:e) into [out:p) in reverse order. |
| rotate(b,m,e) | Rotate elements: treat [b:e) as a circle with the first element right after the last. Move *b to *m and in general move *(b+i) to *((b+i+(e-m))%(e-b)). |
| p=rotate_copy(b,m,e,out) | Copy [b:e) into a rotated sequence [out:p). |
| random_shuffle(b,e) | Shuffle elements of [b:e) into a distribution using the default uniform random number generator. |
| random_shuffle(b,e,f) | Shuffle elements of [b:e) into a distribution using f as a random number generator. |

A shuffle algorithm shuffles its sequence much in the way we would shuffle a pack of cards; that is, after a shuffle, the elements are in a random order, where “random” is defined by the distribution produced by the random number generator.

Please note that these algorithms do not know if their argument sequence is a container, so they do not have the ability to add or remove elements. Thus, an algorithm such as remove cannot shorten its input sequence by deleting (erasing) elements; instead, it (re)moves the elements it keeps to the front of the sequence:

```
```cpp
typedef vector<int>::iterator VII;

void print_digits(const string& s, VII b, VII e)
{
    cout << s;
    while (b!=e) { cout << *b; ++b; }
    cout << "\n";
}
```
```