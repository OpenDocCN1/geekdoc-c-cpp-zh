```
hashValue = hashValue % hash->tableSize;
}
return -1;
}
```

An insert node function is used to add values to the array. First hash is calculated. Then we try to place that value in the Hash-Table. We look for empty node or lazy deleted node to insert value. In case insert did not success, we try new location using a resolver function.

# Example 12.6:

```
int HashFind(hashPtr hash, int value)
{
    int hashValue = ComputeHash(value, hash->tableSize);
    for (int i = 0; i < hash->tableSize; i++)
    {
        if (hash->intArray[hashValue] == value || hash->intArray[hashValue] == EMPTY_NODE)
        {
            break;
        }
        hashValue = hashValue + ResolverFun(i);
        hashValue = hashValue % hash->tableSize;
    }

    if (hash->intArray[hashValue] == value)
        return hashValue;
    else
        return -1;//value not found
}
```

Find node function is used to search values in the array. First hash is calculated. Then we try to find that value in the Hash-Table. We look for over desired value or empty node. In case we find the value that we are looking, then we return that value or we return -1. We use a resolver function to find the next probable index to search.