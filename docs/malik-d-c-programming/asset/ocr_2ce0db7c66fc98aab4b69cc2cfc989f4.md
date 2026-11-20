```
intQueue.push(50);       //Line 4
intQueue.push(33);       //Line 5
cout << "Line 6: The front element of intQueue: "
     << intQueue.front() << endl;   //Line 6
cout << "Line 7: The last element of intQueue: "
     << intQueue.back() << endl;    //Line 7
intQueue.pop();          //Line 8
cout << "Line 9: After the pop operation, "
     << "the front element of intQueue: "
     << intQueue.front() << endl;   //Line 9
cout << "Line 10: intQueue elements: "; //Line 10
while (!intQueue.empty())
{
    cout << intQueue.front() << " "; //Line 12
    intQueue.pop();                  //Line 13
}
cout << endl;            //Line 14
return 0;
}
```

# Sample Run:

Line 6: The front element of intQueue: 26
Line 7: The last element of intQueue: 33
Line 9: After the pop operation, the front element of intQueue: 18
Line 10: intQueue elements: 18 50 33

The preceding output is self-explanatory. The details are left as an exercise for you.

# Containers, Associated Header Files, and Iterator Support

The previous sections discussed various types of containers. Recall that every container is a class. The definition of the class implementing a specific container is contained in the header file. Table 21-21 describes the container, its associated header file, and the type of iterator supported by the container.