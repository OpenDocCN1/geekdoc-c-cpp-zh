| push_back | This function is used to add an element to the end of a vector after its current last element and increase the size of the vector container by 1. Following is its general declaration:

void push_back(element);

This function takes one argument element that specifies an element we want to add at the end of a vector container. The program # 2 demonstrates this function in details. |
| :--- | :--- |
| pop_back() | This function is used to remove the last element of a vector and reduces its size by one. Following is its general declaration:

void pop_back();

The program # 3 demonstrates this function in details. |
| erase() | This function is used to remove a single element or a range of contiguous elements from a vector container and reduces its size by the number of elements removed. Following are the general declarations of the erase() function:

void erase( Iterator position);
void erase( Iterator start_position, Iterator end_position);

The first declaration of the erase() function removes a single element from a vector container at a time. It takes a single argument of type iterator that specifies the position of the element we want to delete. The second declaration of the erase() function removes a range of contiguous elements from a vector container. The second declaration of the erase() function takes two arguments of type iterator. The first argument start_position specifies the starting position or the first element of a range we want |