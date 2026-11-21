```
% Format: plotxywithcell (x,fn handle, cell array)
lenrca = length (rca);
y = fnhan (x);
for i = 1:lenrca
    subplot (1,lenrca,i)
    fnh = str2func (rca {i} );
    fnh (x,y)
    title (upper (rca {i} ))
    xlabel ( 'x' )
    ylabel (func2str (fnhan))
end
end
```

For example, the function could be called as follows:

```
>> anfn = @ (x) x .^ 2;
>> x = 1:2:9;
>> rca = {'bar', 'area', 'plot'};
>> plotxywithcell (x, anfn, rca)
```

The function is general and works for any number of plot types stored in the cell array.

![](bbox=[0.3, 0.54, 0.88, 0.9])

FIGURE 11.28 Subplot showing different file types with their names as titles