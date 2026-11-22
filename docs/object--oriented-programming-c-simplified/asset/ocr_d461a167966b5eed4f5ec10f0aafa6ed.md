```
exit(1);
}
cout << "\n\nEnter the value of the node to be
inserted :> ";
cin >> data;
link.insert(position, data);
cout << "\n\nThe list after insertion is \n";
link.display(1);
}

OUTPUT :
Enter the elements of the list terminated by negative number :
10 20 30 40 50 60 -2
The list before any operation is performed (LIFO) :
60->50->40->30->20->10->NULL
Total node :-6
Enter the position where node is to be inserted :3
Enter the value of the node to be inserted :-90
The list after insertion is :
60->50->90->40->30->20->10->NULL
```

![](bbox=[0.213, 0.513, 0.786, 0.738])

Figure 15.17. Output screen of program.

```
/*PROGRAM : TO DELETE A NODE FROM A LINKED LIST*/
#include <iostream.h>
#include <process.h> //for exit() function
struct node
```