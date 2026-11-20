```
// remove all elements from Stack
while (true) {
    popValue = stack.pop(); // pop from doubleStack
    System.out.printf("%.1f ", popValue);
}
}
catch(NoSuchElementException noSuchElementException) {
    System.err.println();
    noSuchElementException.printStackTrace();
}
}
// test push method with integer stack
private static void testPushInteger(
    Stack<Integer> stack, int[] values) {
    System.out.printf("%n%sPushing elements onto integerStack%n");
    // push elements to Stack
    for (int value : values) {
        System.out.printf("%d ", value);
        stack.push(value); // push onto integerStack
    }
}
// test pop method with integer stack
private static void testPopInteger(Stack<Integer> stack) {
    // pop elements from stack
    try {
        System.out.printf("%nPopping elements from integerStack%n");
        int popValue; // store element removed from stack
        // remove all elements from stack
        while (true) {
            popValue = stack.pop(); // pop from intStack
            System.out.printf("%d ", popValue);
        }
    }
    catch(NoSuchElementException noSuchElementException) {
        System.err.println();
        noSuchElementException.printStackTrace();
    }
}
}
}
}
}
}
```

```
Pushing elements onto doubleStack
1 1 2 2 3 3 4 4 5 5
Popping elements from doubleStack
5.5 4.4 3.3 2.2 1.1
java.util.NoSuchElementException: Stack is empty, cannot pop
at Stack.pop(Stack.java:28)
at StackTest.testPopDouble(StackTest.java:44)
at StackTest.main(StackTest.java:16)
```

Fig. 20.8 | Stack generic class test program. (Part 2 of 3).