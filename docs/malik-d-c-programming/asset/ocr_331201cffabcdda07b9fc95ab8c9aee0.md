13. After the execution of the statement in Line 5, `trail` is `nullptr`, so `trail->info` does not exist. This code will result in a run-time error.

15. 33 62 28

17. nodeType *head, *p, *q;
head = new nodeType;
head->info = 72;
head->link = nullptr;
p = new nodeType;
p->info = 43;
p->link = head;
head = p;
p = head->link;
q = new nodeType;
q->info = 8;
q->link = nullptr;
p->link = q;
p = new nodeType;
q = new nodeType;
q->info = 12;
q->link = p;
head->link = q;

p = head;
while (p != nullptr)
{
   cout << p->info << " ";
   p = p->link;
}
cout << endl;

The output of this code is: 43 12 72 8

19. a. The function begin returns an iterator to the first node of a linked list.
b. The function end returns an iterator one past the last node of a linked list.

21. The item to be deleted is not in the list.
88 72 36 26 48 45

23. The answer to this question is available at the Web site accompanying this book.

25. The answer to this question is available at the Web site accompanying this book.