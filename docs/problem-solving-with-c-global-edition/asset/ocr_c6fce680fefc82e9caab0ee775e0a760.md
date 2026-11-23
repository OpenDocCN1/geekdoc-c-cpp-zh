# DISPLAY 18.10 Program Using the Stack Template Class (part 2 of 2)

```
25      cout << s.top();
26      s.pop();
27      }
28      cout << endl;
29
30      return 0;
31      }
```

The member function pop removes one element, but does not return that element. pop is a void function. So, we need to use top to read the element we remove.

# Sample Dialogue

Enter a line of text:
straw
Written backward that is:
warts

# SELF-TEST EXERCISES

+   11. What kind of iterators (forward, bidirectional, or random access) does the stack template adapter class have?
+   
+   12. What kind of iterators (forward, bidirectional, or random access) does the queue template adapter class have?
+   
+   13. If s is a stack<char>, what is the type of the returned value of s.pop()?

# Associative Containers set and map

Associative containers are basically very simple databases. They store data, such as structs or any other type of data. Each data item has an associated value known as its key. For example, if the data is a struct with an employee's record, the key might be the employee's Social Security number. Items are retrieved on the basis of the key. The key type and the type for data to be stored need not have any relationship to one another, although they often are related. A very simple case is when the each data item is its own key. For example, in a set every element is its own key.

The set template class is, in some sense, the simplest container you can imagine. It stores elements without repetition. The first insertion places an element in the set. Additional insertions after the first have no effect, so no element appears more than once. Each element is its own key; basically, you