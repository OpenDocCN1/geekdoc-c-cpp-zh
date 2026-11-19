```
front = 0;
return true;
}
```

```
int PriQueue::getMax(void) { // get & remove max value from priority queue
int i, max, imax;
if (front < rear) {
    max = buffer[front];
    imax = front; // imax holds the index of current max value
    for (i=front;i<rear;i++) {
        if (max < buffer[i]) {
            max = buffer[i];
            imax = i;
        }
    }
    for (i=imax;i<rear-1;i++)
        buffer[i]=buffer[i+1]; // remove the max value
    rear = rear - 1;
    return max;
}
else {
    cout<< "Error: Queue empty"<<endl;
    return -1;
}
}
```

```
void main() {
    // main function must be outside any class
    Queue Q1(5); // will call constructor Queue(int)
    Q1.enqueue(2); // insert 2 into Q1
    Q1.enqueue(8); // insert 8 into Q1
    int x = Q1.dequeue();
    int y = Q1.dequeue();
    cout << "x = " << x << "y = " << y << endl;
    Queue *Q2 = new Queue(4); // will call constructor Queue(int)
    Q2->enqueue(12); // insert 12 into Q2
    Q2->enqueue(18); // insert 18 into Q2
    x = Q2->dequeue();
    y = Q2->dequeue();
    cout << "x = " << x << "y = " << y << endl;
    PriQueue *Q3 = new PriQueue(4); // will call constructor Queue(int)
    Q3->enqueue(12); // insert 12 into Q3
    Q3->enqueue(18); // insert 18 into Q3
    Q3->enqueue(14); // insert 14 into Q3
    x = Q3->getMax();
    y = Q3->getMax();
}
```