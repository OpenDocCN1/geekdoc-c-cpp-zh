```
}
int Heap::get_right_child_index(int index)
{
   return 2 * index + 1;
}
int Heap::get_parent_index(int index)
{
   return index / 2;
}
int Heap::get_left_child(int index)
{
   return elements[2 * index];
}
int Heap::get_right_child(int index)
{
   return elements[2 * index + 1];
}
int Heap::get_parent(int index)
{
   return elements[index / 2];
}
int main()
{
   Heap tasks;
   tasks.push(2);
   tasks.push(3);
   tasks.push(2);
   tasks.push(1);
   tasks.push(4);
   tasks.push(9);
   tasks.push(1);
   tasks.push(5);
   while (tasks.size() > 0)
   {
      int task = tasks.top();
      tasks.pop();
      cout << task << endl;
   }
   return 0;
}
```

# Program Run

```
9
5
4
3
2
2
1
1
```