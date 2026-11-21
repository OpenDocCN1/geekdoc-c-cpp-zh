Here is a function that implements this algorithm:

```
function indexvec = createind(vec)
% createind returns an index vector for the
% input vector in ascending order
% Format: createind(inputvector)
% Initialize the index vector
len = length(vec);
index = 1:len;

for i = 1:len-1
    indlow = i;
    for j=i+1:len
        % Compare values in the original vector
        if vec(indvec(j)) < vec(indvec(indlow))
            indlow = j;
        end
    end
    % Exchange elements in the index vector
    temp = indvec(i);
    indvec(i) = indvec(indlow);
    indvec(indlow) = temp;
end
end
```

For example, for the grades vector just given:

```
>>> clear grade_index

>>> grade_index = createind(grades)
grade_index =
     2     5     1     6     4     3

>>> grades(grade_index)
ans =
    70    80    85    91    95   100
```

# ## 12.4.1 Indexing into Vectors of Structures

Often, when the data structure is a vector of structures, it is necessary to iterate through the vector in order by different fields. For example, for the _packages_ vector defined previously, it may be necessary to iterate in order by the _cost_ or by the _price_ fields.

Rather than sorting the entire vector of structures based on these fields, it may be more efficient to index into the vector based on these fields; so, for example, to have an index vector based on _cost_ and another based on _price_.