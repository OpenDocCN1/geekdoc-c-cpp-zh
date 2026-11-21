```
void mapFuncName(T &);
```

where T is the input datatype, i.e., the input should be passed by reference, and (ii) a QtFuture<void> reference is returned as on line 18, as no results can be retrieved explicitly. The QtFuture<void> reference can be used to check the termination of the “mapping” (as on line 22) or to cancel or pause the task (with methods cancel() and pause(), respectively).

QtConcurrent can work with both STL containers like vector<> and Qt containers like QVector<> and QList<>. Performance is better though if a container that provides random-access iterators is used, like the ones listed above. QtConcurrent can operate on a range of input (e.g., specified by the begin() and end() iterators on lines 18 and 19) or a whole container.

If the input data are to be preserved, the QtConcurrent::mapped() function can be used instead as shown below, creating a new container with the results:

# Listing 9.4: An example of QtConcurrent::mapped() application. Only the differences with Listing 9.3 are shown.

```
// File : concurrentmapped/mapped.cpp
.
.
double func(const double x)
{
    return a*x + b;
}
// -----------------------------------------------------------
// main(int argc, char *argv[])
{
    int N = atoi(argv[1]);
    vector<double> data;
    // populate the input data
    for(int i=0;i<N;++i)
        data.push_back(i);
    QFuture<double> res = QtConcurrent::mapped(data ,
                                               func);
    res.waitForFinished();
    QList<double> y = res.results();
    cout << "Calculated " << y.size() << " results\n";
    cout << "Results \n";
    for(QFuture<double>::const_iterator iter = res.begin(); iter != res.end(); ++iter)
        cout << *iter << endl;
    .
    .

```

The differences from QtConcurrent::map() are limited to the mapping function signature and the treatment of the QtFuture<> object returned. The signature has to be: