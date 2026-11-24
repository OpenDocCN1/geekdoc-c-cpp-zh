```
d. ex3.erase(ex3.begin()+4);
cout << ex3[3] << " " << ex3[4] << " " << ex3[5];
c. ex3.insert(ex3.begin(), 99);
ex3.pop_back();
cout << *ex3.begin();
f. deque<int>::iterator i = ex3.begin();
while (i != ex3.end())
    if (i%2 == 1)
        ex3.erase(i);
    else
        ++i;
for (i = ex3.begin(); i != ex3.end(); i++)
    cout << *i << endl;
```

4. Given the following list initialization:

```
int fill[] = {1,2,3,4,5};
list<int> ex4(fill, fill+sizeof(fill)/sizeof(int));
```

What is wrong with the following statement?

```
cout << *ex4.rend() << endl;
```

5. Given the following stack operations:

```
stack<char> ex5;
ex5.push('r'); ex5.push('a'); ex5.push('h'); ex5.push('c');
while(!ex5.empty())
{
    cout << ex5.front(); ex5.pop();
}
```

What is output?

6. Given the following queue operations:

```
queue<string> ex6;
ex6.push("Co"); ex6.push("nt"); ex6.push("ai"); ex6.push("ner");
while(!ex6.empty())
{
    cout << ex6.top(); ex6.pop();
}
```

What is output?

7. Given the following priority_queue operations:

```
priority_queue<float> ex7;
ex7.push(1.8); ex7.push(5.2); ex7.push(3.4); ex7.push(6.7);
while(!ex7.empty())
{
    cout << ex7.top() << " "; ex7.pop();
}
```

What is output?

8. a. Write the declaration for a vector of int values, initialized to the numbers 1 through 10. You will need to define an array as part of the initialization process.
b. Write the declaration for an empty deque of int values.
c. Write statements that twice copy the contents of the vector declared in part (a) into the deque declared in part (b). The first time, the elements should be pushed in order at the back of the deque; the second time, they should be pushed at the front so that they are in reverse order within the deque. Afterward, the values of front