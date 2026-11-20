```
return (wd * hg / 2);
}
};

// Main function
int main() {
shape *sh;
rectangle rc(10,7);
triangle tr(10,5);

// store the address of Rectangle
sh = &rc;

// call rectangle area.
sh->area();

// store the address of Triangle
sh = &tr;

// call triangle area.
sh->area();

return 0;
}
```

# Output:

The Parent class area :
The Parent class area :

# Data Abstraction

Data abstraction refers to simply exposing important information to the outer world while hiding background details, i.e. to represent the needed information in a programme without displaying the intricacies.