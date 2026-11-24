```
58. main()
{
  int bitfield: 2;
  bitfield=3;
  printf("The value of bitfield is %d", bitfield);
}
```

```
59. int parity=1;
struct dataobject
{
  int paritybits: parity;
  int data;
};
main()
{
  int i count=0;
  struct dataobject obj={0, 2, 23};
  while(obj.data!=0)
  {
    if(obj.data%2==0)
    {
      count++;
      obj.data=obj.data>>1;
    }
    if(count%2==0)
    {
      obj.paritybits=0;
      printf("The data has even parity");
    }
    else
    {
      obj.paritybits=1;
      printf("The data has odd parity");
    }
  }
}
```

```
60. struct dataobject
{
  int paritybits: 1;
  int data;
};
main()
{
  int i, count=0;
  struct dataobject obj={0, 2, 23};
  while(obj.data!=0)
  {
    if(obj.data%2==0)
    {
      count++;
      obj.data=obj.data>>1;
    }
  }
}
```