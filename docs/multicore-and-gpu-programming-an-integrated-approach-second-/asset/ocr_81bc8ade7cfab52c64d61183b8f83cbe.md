```
template<typename T> void Consumer<T>::operator()() {
while (*exitFlag == false) {
resAvail->acquire(); // wait for an available item

if (*exitFlag) return; // stop immediately on termination

T2.lock();
Item = buffer[out]; // take the item out
out = (out + 1) % BUFSIZE; // update the out index
T2.unlock();
slotsAvail->release(); // signal for a new empty slot

if (*consume(item)) break; // time to stop?
}

// only the thread initially detecting termination reaches here
*exitFlag = true;
resAvail->release(numConsumers - 1);
slotsAvail->release(numProducers);
}
..
..
int produce() {
// to be implemented
int aux = rand();
return aux;
}
..
bool consume(int ) {
// to be implemented
cout << "e"; // just to show something is happening
if (i % 10 == 0) return true;
else return false;
}
..
int main(int argc, char *argv[]) {
bool exitFlag = false;
Producer<int>::InitClass(&buffSlots, &avail, buffer, &produce, &~
Consumer<int>::InitClass(&buffSlots, &avail, buffer, &consume, %~
, N, &exitFlag);
..
}
```

Other key differences between Listings 3.13 and 3.14 are:

+   • The thread that detects the end of execution (line 59) makes sure that all the other threads of both types are able to terminate by incrementing appropriately both resAvail and slotsAvail (lines 64-65).