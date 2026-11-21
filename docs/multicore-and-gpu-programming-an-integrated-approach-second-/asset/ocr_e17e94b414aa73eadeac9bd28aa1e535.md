```
```cpp
template <typename T>
class Monitor {
private:
    mutex l;
    condition_variable full, empty;
    int in : out;
    int N;
    T *buffer;
public:
    void put(T);
    T get();
    Monitor(int n = BUFFSIZE);
    ~Monitor();
};
//
-----------------------------------------------------
template <typename T>
void Monitor<T>::put(T i) {
    unique_lock <mutex> ul(l);
    while (count == N)
        full.wait(ul);
    buffer[in] = i;
    in = (in + 1) % N;
    count++;
    empty.notify_one();
}
//
-----------------------------------------------------
template <typename T>
T Monitor<T>::get() {
    unique_lock <mutex> ul(l);
    while (count == 0)
        empty.wait(ul);
    T temp = buffer[out];
    out = (out + 1) % N;
    count--;
    full.notify_one();
    return temp;
}
******************************************************************
template <typename T>
class Producer {
private:
    static semaphore numProducts;
    static int ID;
    static Monitor<T> *mon;
public:
    static T *(produce());
    static void initClass(int numP, Monitor<T> *m, T(*prod)());
Producer<T>(int i) : ID(i) {}
void operator()();
```
```