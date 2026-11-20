
when you want to cast between related types—for example, telling the compiler to treat a `double` as an `integer` so that you can truncate it—e.g. `static_cast<int>(3.4)`. The type being cast to is provided in brackets after the name of the cast.

In this case, though, we want to completely ignore the type system and have the compiler reinterpret a series of bytes as belonging to a totally different type. To achieve this feat, we need `reinterpret_cast`. For example, to treat an array of integers as an array of characters, we can write

```
int x[10];
reinterpret_cast<char*>(x);
```

By the way, working with binary data is one of the few places where a `reinterpret_cast` is a good idea. Whenever you see a `reinterpret_cast`, be suspicious! It is a powerful way of making the compiler to do things that it normally wouldn't do, and, as a result, the compiler will not check the code that uses the cast as carefully as it checks other code. In this particular case, we really are trying to get memory that is just a sequence of bytes, so it's what we need; but if that's not your intent, it's not a good idea to use `reinterpret_cast`.

## An example of binary I/O

Finally, we can demonstrate binary input and output! This sample code fills an array and then writes it into the file. It uses the `write` method we saw earlier, taking a `char*` for the source data, and the size of the data to write from that source. In this case, the source is our array, and the size of the array is the length of the array in bytes.

```
int nums[10];

for (int i = 0; i < 10; i++)
{
    nums[i] = i;
}
a_file.write(reinterpret_cast<char*>(nums), sizeof(nums));
```

We start with an array of integers, but by casting it to a `char*`, it will be treated as simply an array of bytes, which will be written directly to disk. When we later read in those bytes again, it will put back into memory exactly the same set of bytes, and we can then cast that memory back to an integer to get the exact same value.

Notice that the size to write is provided by the `sizeof` operator. The `sizeof` command is very useful for getting the size of a particular variable. In this case, it returns the total number of bytes that make up the array `nums`.

Be careful when using `sizeof` on a pointer, though. When you give it a pointer, it gives you the size of the pointer, not the size of the memory pointed to. The code above works because `nums` is declared as an array rather than a pointer, and `sizeof` knows the total size of the array. If you have a pointer variable, `int *p_num`, the size of that variable is (usually) 4 bytes because that's all it needs to hold an address. If you want the size of the pointed-to thing, you can write `sizeof(*p_num)`. Here, the result will be the same as `sizeof(int)`. If the pointer points to an array (if you had written `int *p_num = new int[length]`), you can get the total size like so: `sizeof(*p_num) * length`.

You can also use the write method to write a structure directly into your file. For example, let's say that you have a structure

```
struct PlayerRecord
{
    int age;
    int score;
};
```

You can simply create an instance of PlayerRecord and write it into the file:

```
PlayerRecord rec;
rec.age = 10;
rec.score = 890;

a_file.write(reinterpret_cast<char*>(&rec), sizeof(rec));
```

Notice that we take the address of rec in this case, to pass in a pointer to the structure.

## Storing classes in a file

What if we decided to add a non-basic data type to our structure? For example, what if we put a string into the structure?

```
struct PlayerRecord
{
    int age;
    int score;
    string name;
};
```

In this case, we've simply added the name of the player as a string to the structure. But now if we were to write it into the file, what would happen when we got to the string? It would write the information that is stored inside the string—but it probably wouldn't write the content of the string itself.

The string type is implemented as a pointer to a string (possibly along with some other data, such as the length of the string). When we write out the struct as binary data, it will write out what is stored directly in the string—the pointer and the length. But this pointer is only meaningful while your program is running! The actual pointer value—the memory address—isn't useful once your program quits because there's no longer anything at that address. The next time someone reads in the structure, it will get a pointer that points to memory that hasn't been properly allocated, or that points to data that has nothing to do with the string.

We need to come up with a fixed, well-defined format to represent our binary data on disk, rather than blindly writing out the structure itself directly to disk. Our format will be that we write the characters of the string and the size of the string (the size is needed for reasons that will become clear very soon). Let's see what that would look like.

```
PlayerRecord rec;
rec.age = 11;
rec.score = 200;
rec.name = "John";
```

```
fstream a_file("records.bin", ios::trunc | ios::binary | ios::in | ios::out);
```

```
a_file.write(reinterpret_cast<char*>(&rec.age), sizeof(rec.age));
a_file.write(reinterpret_cast<char*>(&rec.score), sizeof(rec.score));
int len = rec.name.length();
a_file.write(reinterpret_cast<char*>(&len), sizeof(len));
a_file.write(rec.name.c_str(), len + 1); // + 1 for the null terminator
```

First, notice the use of the c_str method to get a pointer to the string of characters in memory, as opposed to using the string object itself, which has no guaranteed layout in memory. If your string reads "abc", then calling c_str will give you the address of a sequence of characters with the letters "abc". This string will end with a character having the value 0; this 0 byte is called the null terminator, and it indicates the end of the string.78 A string in this format is called a C string because in C, the C string was the only string format universally available.

It's OK that we are writing character data into the binary file; even though we're writing characters into the file, this is still writing binary data—it just happens to be binary data that is also human-readable.

It's also perfectly fine that we aren't writing out the exact structure we started with—what matters is that we can convert the format of the file on disk into an object in memory, not that we directly write the bytes from memory onto the disk. A file format is a representation of data; a structure is another representation of data. The two are storing the same data, but the format of the structure in memory doesn't need to be the same as the format of the data in the file.

## Reading from a file

To read back from a binary file, we will use the aptly named read method. The read method's arguments are nearly equivalent to the arguments to write: a place to put the data and the amount of data to read.79 To read back an integer from a file, we would write this code:

```
int x = 3;
a_file.read(reinterpret_cast<char*>(&x), sizeof(x));
```

When you work with files, you will need ways to both write and read each kind of data structure you want to store in the file. Let's look at how to read back a PlayerRecord. First, we'll do the easy part, resetting our file position and then reading in the fields age and score that were written directly to disk without changing their format.

```
a_file.seekg(0, ios::beg);
```

```
PlayerRecord in_rec;
```

```
if (!a_file.read(reinterpret_cast<char*>(&in_rec.age), sizeof(in_rec.age)))
```

78 Sometimes you will see the null terminator written as '\0'. This is perfectly legitimate way of writing it. The difference between 0 and '\0' is that if you write '\0' then the native variable type is a char, otherwise it is an integer that is converted into a char. For our purposes, either one is fine.

79 One notable difference is that the pointer passed to write may be const, meaning you can pass a pointer to a const object to be written. In this case, by the way, if you're passing in a const object, you need to use reinterpret_cast<const char*>(notice const in the cast).
