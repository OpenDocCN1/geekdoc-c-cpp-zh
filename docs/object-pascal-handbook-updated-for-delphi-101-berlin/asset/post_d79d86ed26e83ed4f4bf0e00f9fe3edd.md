
The use of *string concatenation* for adding content to an existing string is generally very fast and has no significant drawback. While there are alternative approaches, concatenating strings is fast and powerful. This is not true for many programming languages these days.

Now I can guess this description can be a little confusing, so let's look at the use of strings in practice. In a while I'll get to a demo showcasing some of the operations above, including reference counting and copy-on-write. Before we do so, however, let me get back to the string helper operations and some other fundamental RTL functions for strings management.

Before we proceed further, let me examine some of the elements of the previous list in terms of actual code. Given string operations are quite seamless it is difficult to fully grasp what happens, unless you start looking inside the strings memory structure, which I'll do later in this chapter, as it would be too advanced for now. So let's start with some simple string operations, extracted from the Strings101 application project:

```
var
  String1, String2: string;
begin
  String1 := 'hello world';
  String2 := String1;
  Show('2: ' + String1);
  Show('2: ' + String2);
  String2 := String2 + ', again';
  Show('1: ' + String1);
  Show('2: ' + String2);
end;
```

This first snippet, when executed, shows that if you assign two strings to the same content, modifying one won't affect the other. That is, String1 is not affected by the changes to String2:

```
2: hello world
2: hello world
1: hello world
2: hello world, again
```

Still, as we'll figure out better in a later demo, the initial assignment doesn't cause a full copy of the string, the copy is delayed (again, a feature called copy-on-write).

Another important feature to understand is how the length is managed. If you ask for the length of a string, you get the actual value (which is stored in the string metadata, making the operation very fast). But if you call SetLength, you are allocating memory, which most often will be not initialized. This is generally used when passing the string as a buffer to an external system function. If you need a blank string, instead, you can use the pseudo-constructor (create). Finally, you can use SetLength to trim a string. All of these are demonstrated by the following code:

```
var
  string1: string;
begin
  string1 := 'hello world';
  Show(string1);
  Show('Length: ' + string1.Length.ToString);
  SetLength(string1, 100);
  Show(string1);
  Show('Length: ' + string1.Length.ToString);
  string1 := 'hello world';
  Show(string1);
  Show('Length: ' + string1.Length.ToString);
  string1 := string1 + string.Create(' ', 100);
  SetLength(string1, 100);
  Show(string1);
  Show('Length: ' + string1.Length.ToString);
end;
```

The output is more or less the following:

```
hello world
Length: 11

Length: 100
hello world
Length: 11
hello world                                                
Length: 100
```

The third concept I want to underline in this section is that of an empty string. A string is empty when its content is an empty string. For both assignment and testing you can use two consecutive quotes, or specific functions:

```
var
  string1: string;
begin
  string1 := 'hello world';
  if string1 = '' then
    Show('Empty');
  else
    Show('Not empty');
  string1 := ''; // or string1.Empty;
  if string1.IsEmpty then
    Show('Empty');
  else
    Show('Not empty');
end;
```

With this simple output:

```
Not empty
Empty
```

## Passing Strings as Parameters

As I’ve explained, if you assign a string to another, you are just copying a reference, while the actual string in memory is not duplicated. However, if you write code that changes that string (and only at that point) the string is first copied, and then modified.

Something very similar happens when you pass a string as parameter to a function or procedure. By default, you get a new reference and if you modify the string in the function, the change doesn’t affect the original string. If you want a different behavior, that is the ability to modify the original string in the function, you need to pass the string by reference, using the var keyword (as it happens for most other simple and managed data types).

But what if you don’t modify the string passed as parameter? In that case, you can apply an actual optimization by using the const modifier for the parameter. In this case the compiler won’t let you change the string in the function or procedure, but it will also optimize the parameter passing operation. In fact, a const string doesn’t require the function to increase the string reference count when it starts and decrease it when it ends. While these operations are very fast, executing those thousands or millions of times will add a slight overhead to your programs. This is why passing string as const is recommended in cases where the function doesn’t have to modify the value of the string parameter.

In coding terms, these are the declarations of three procedures with a string parameter passed in different ways:

```
procedure ShowMsg1 (str: string);
procedure ShowMsg2 (var str: string);
procedure ShowMsg3 (const str: string);
```

## The Use of [] and String Characters Counting Modes

As you are likely to know if you have used Object Pascal or any other programming language, a key string operation is accessing one of the elements of a string, something often achieved using the square brackets notation ([]), in the same way you access to the elements of an array.

In Object Pascal there are two slightly different ways to perform these operations:

- The Chars [] string type helper operation (the entire list is in the next section) is a read only character access that uses a 0-based index.
- The standard [] string operator supports both reading and writing, and can use either a zero-based or a one-based index depending on a compiler setting.

This is a bit confusing, at first, and does require some clarification, which I'm going to provide after a short historical note. The reason for this note, which you can skip if not interested, is that it would be difficult to understand why the language behaves in the current way without looking at what happened over time.

### note

Let me look back in time for a second, to explain how we got here today. In the early days of the Pascal language, strings were treated like an array of characters in which the first element (that is the 0th element of the array) was used to store the number of valid characters in the string, or the string length. In those days, while the C language had to recompute the length of a string each time, looking for a terminator, Pascal code could just make a direct check to that byte. Given that the byte number 0 was used for the length, it happened that the first actual character stored in the string was at position 1. Over time, almost all other languages had zero-based strings and arrays. Later, Object Pascal adopted 0-based dynamic arrays and most of the RTL and component libraries used 0-based data structures, with strings being a significant exception. While moving to the mobile world, the Object Pascal language designers decided to give “priority” to zero-based strings, allowing developers to still use the older model in case they had existing Object Pascal source code to move over. Needless to say this generated a lot of debate in the developer community.

If we want to draw a comparison to better explain the differences in the base of the index, consider how floors are counted in Europe and in North America (I honestly don’t know about the rest of the world). In Europe the ground floor is floor 0, and the first floor is the one above it (at times formally indicated as “floor one above ground”). In North America, the first floor is the ground floor, and the second floor is the first above ground level. In other words, America uses a 1-based floor index, while Europe uses a 0-based floor index. For strings, instead, the largest majority of programming languages uses the 0-based notation, regardless of the continent they were invented.

Let me explain the situation with string indexes a little better. As I mentioned above, the chars[] notation invariably uses a zero-based index. So if you write

```
var
  string1: string;
begin
  string1 := 'hello world';
  Show(string1.Chars[1]);
```

the output will be:

e

What if you use the direct [] notation, that is what will be the output of:

```
Show (string1[1]);
```
