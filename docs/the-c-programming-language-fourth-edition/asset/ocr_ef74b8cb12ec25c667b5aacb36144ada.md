p.first is initialized to x and p.second is initialized to y pair p {p2}

Construct from the pair p2: pair p {p2.first,p2.second};

pair p {piecewise_construct,t,t2}

p.first is constructed from the elements of tuple t, and

p.second is constructed from the elements of tuple t2

p.~pair()

Destructor: destroy t.first and t.second

p2=p

Copy assignment: p2.first=p.first and p2.second=p.second

p2=move{p}

Move assignment:

p2.first=move(p.first) and p2.second=move(p.second)

p.swap(p2)

Exchange the values of p and p2

An operation on pair is noexcept if the corresponding operations on its elements are. Similarly, copy or move operations exist for a pair if the corresponding operations on its elements do.

The elements first and second are members that we can directly read and write. For example: ptg10564057

void f()

{