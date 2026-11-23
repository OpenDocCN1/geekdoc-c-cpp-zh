# Example 12.7:

```
int HashDelete(hashPtr hash, int value)
{
    int hashValue = ComputeHash(value, hash->tableSize);
    for (int i = 0; i < hash->tableSize; i++)
    {
        if(hash->intArray[hashValue] == EMPTY_NODE)
            return -1;
        if(hash->intArray[hashValue] == value)
        {
            hash->intArray[hashValue] = LAZY_DELETED;
            return 1;//deleted properly
        }
        hashValue = hashValue + ResolverFun(i);
        hashValue = hashValue%hash->tableSize;
    }
    return -1; //value not found
}
```

Delete node function is used to delete values from a Hashtable. We do not actually delete the value we just mark that value as LAZY_DELETED. Same as the insert and search we use resolverFun to find the next probable location of the key.

# Example 12.8:

```
void PrintHash(hashPtr hash, int tableSize)//print key wise values
{
    for (int i = 0; i < hash->tableSize; i++)
        printf("index %d value :: %d \\n", i, hash->intArray[i]);
}
```

```
int main()
```