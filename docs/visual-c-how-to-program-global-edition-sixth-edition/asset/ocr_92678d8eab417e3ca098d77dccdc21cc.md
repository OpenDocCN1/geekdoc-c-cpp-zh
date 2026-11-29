```
// create truth table for && (boolean logical AND) operator
Console.WriteLine("Boolean logical AND (&)");
Console.WriteLine($"{\"false & false:\",-20} {false & false}");
Console.WriteLine($"{\"false & true:\",-20} {false & true}");
Console.WriteLine($"{\"true & false:\",-20} {true & false}");
Console.WriteLine($"{\"true & true:\",-20} {true & true}");

// create truth table for | (boolean logical inclusive OR) operator
Console.WriteLine("Boolean logical inclusive OR (|)");
Console.WriteLine($"{\"false | false:\",-20} {false | false}");
Console.WriteLine($"{\"false | true:\",-20} {false | true}");
Console.WriteLine($"{\"true | false:\",-20} {true | false}");
Console.WriteLine($"{\"true | true:\",-20} {true | true}");

// create truth table for ^ (boolean logical exclusive OR) operator
Console.WriteLine("Boolean logical exclusive OR (^)");
Console.WriteLine($"{\"false ^ false:\",-20} {false ^ false}");
Console.WriteLine($"{\"false ^ true:\",-20} {false ^ true}");
Console.WriteLine($"{\"true ^ false:\",-20} {true ^ false}");
Console.WriteLine($"{\"true ^ true:\",-20} {true ^ true}");

// create truth table for ! (logical negation) operator
Console.WriteLine("Logical negation (!)");
Console.WriteLine($"{\"false:\",-20} {!false}");
Console.WriteLine($"{\"true:\",-20} {!true}");
}
```

Conditional AND (&&)
false && false: False
false && true: False
true && false: False
true && true: True

Conditional OR (||)
false || false: False
false || true: True
true || false: True
true || true: True

Boolean logical AND (&)
false & false: False
false & true: False
true & false: False
true & true: True

Boolean logical inclusive OR (|)
false | false: False
false | true: True
true | false: True
true | true: True

Boolean logical exclusive OR (^)
false ^ false: False