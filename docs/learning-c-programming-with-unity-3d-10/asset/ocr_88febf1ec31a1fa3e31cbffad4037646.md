Of course, we're not limited to a short Debug.Log statement within the curly braces that fill in the delAnonexpression. We can add much more complex code there in a bit. One important feature we must not forget is the final semicolon that finishes off the delegate(){}; declaration. To further simplify without any parameters, we could use the following code:

```
using UnityEngine;
using System.Collections;
public class LambdaExpressions : MonoBehaviour
{
    delegate void MyDelegate();
    //Use this for initialization
    void Start ()
    {
        MyDelegate myDelegatedTask = delegate()
        {
            Debug.Log("Hello from anon.");
        };
        myDelegatedTask();
    }
}
```

Before we get too far into using these anonymous functions, there's a reason for why these were replaced by a more modern version of the same system. Lambda expressions reduce the complexity further by allowing you to create an anonymous expression with even less setup.

Just for clarity, the above statement can be rewritten such that the delegate() looks like any other function.

```
using UnityEngine;
using System.Collections;
public class LambdaExpressions : MonoBehaviour
{
    delegate void MyDelegate();
    //Use this for initialization
    void Start ()
    {
        MyDelegate myDelegatedTask =
        delegate()
        {
            Debug.Log("Hello from anon.");
        };
        myDelegatedTask();
    }
}
```

# 7.21.2 Lambda Expressions

Lambda expressions are best recognized by the => operator. This is sometimes called either the becomes or the points to operator. This wording is used because the left side becomes the expression to the right side of the => operator. This works the same as the assignment operator =, only we're assigning a variable the result of an expression. The following code sample simply takes out some of the extra syntax used by the anonymous expression.

# 7.21.2.1 A Basic Example

To follow along with this section, take a look at the Lambdas project found in the downloaded Unity projects form GitHub. This code is found in the LambdaExpressions.cs file, which has been attached to the Main Camera in the scene.