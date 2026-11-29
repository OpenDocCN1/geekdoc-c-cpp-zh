```
sa=v
```

Assign v to each element referred to by sa

```
sa@=va
```

```
sa[i]@=va[i] for each element of sa;
```

@ can be /, %, +, -, ^, &, |, <<, or >> ptg10564057

A user cannot directly create a slice_array. Instead, the user subscripts a valarray to create a slice_array for a given slice. Once the slice_array is initialized, all references to it indirectly go to the valarray for which it is created. For example, we can create something that represents every second element of an array like this:

```
void f(valarray<double>& d)
{
	slice_array<double>& v_even = d[slice(0,d.size()/2+d.size()%2,2)];
	slice_array<double>& v_odd = d[slice(1,d.size()/2,2)];

	v_even *= v_odd; // multiply element pairs and store results in even
	elements v_odd = 0;

	// assign 0 to every odd element of d
}
```

A slice_array can be copied. For example:

# Section 40.5.5

# slice_array

+   1175

```
slice_array<double> row(valarray<double>& d, int i)
```