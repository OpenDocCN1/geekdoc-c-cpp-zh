# ## 9.4.4 Filter-reduce

Similarly to the map-reduce functionality, QtConcurrent offers a pair of filter-reduce methods that first filter elements in a collection before reducing them to a single result.

Qt's implementation in the form of the QtConcurrent::filteredReduced() and QtConcurrent::blockingFilteredReduced() functions requires two functions to be passed as input, one for performing the filtering and one for performing the reduction. The "filtered" function name prefix implies that a new container is created to hold the subset of items generated.

The required signature for the filtering function is the same as the one shown in Listing 9.8, while the reduction step requires a function with the signature shown in Listing 9.6.

The example we examine here is from the realm of statistics: observatories around the world have been trying to discover and track near-earth objects (NEOs), like asteroids and comets, in an attempt to predict and possibly avert a catastrophic collision with Earth. If a collection of such objects were available, one could answer the question of what is the average mass of the ones having a radius above 10 meters with the following code:

Listing 9.10: An example of how Qt's filter-reduce can be applied on a collection of data:

```
```cpp
// File : NEO.cpp
#include <QtConcurrentFilter>

struct NEO
{
    double radius;
    double mass;
    int groupNum;
    ...
};

bool filtFunc(const NEO &x)
{
    return x.radius >= 10;
}

void reduFunc(NEO &x, const NEO &y)
{
    x.mass += y.mass;
    x.groupNum += y.groupNum;
}

int main (int argc, char *argv[])
{
    QVector<NEO> data;
    ...
    double average = QtConcurrent::blockingFilteredReduced(data , filtFunc <-
    . redufunc);
```
```