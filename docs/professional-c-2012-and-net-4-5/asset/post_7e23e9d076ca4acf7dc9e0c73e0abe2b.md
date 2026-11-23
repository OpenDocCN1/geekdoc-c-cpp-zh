
int iterationCount = 0;
bool looping = true;
while ( looping )
{
    try
    {
        // Execute the activity here
        looping = false;
    }
    catch ( Exception ex )
    {
        iterationCount += 1;
        if ( iterationCount >= maxRetries )
            rethrow;
    }
}

You need to replicate the preceding code as an activity and insert the activity you want to execute where the comment is placed. You might consider doing this all within the Execute method of a custom activity. However, there is another way: You can code the whole lot using other activities. Create a custom activity that contains a “hole” into which the end user can place the activity that will be retried, and then a maximum retry count property. The code that follows shows how to do this (code file 04_CustomActivities/Activities/Retry.cs):

```
public class Retry : Activity
{
    public Activity Body { get; set; }

    [RequiredArgument]
    public InArgument<int> NumberOfRetries { get; set; }

    public Retry()
    {
        Variable<int> iterationCount =
            new Variable<int> ( "iterationCount", 0 );
        Variable<bool> looping = new Variable<bool> ( "looping", true );
        this.Implementation = () =>
        {
            return new While
            {
                Variables = { iterationCount, looping },
                Condition = new VariableValue<bool> { Variable = looping },
                Body = new TryCatch
                {
                    Try = new Sequence
                    {
                        Activities =
                        {
                            this.Body,
                            new Assign
                            {
                                To = new OutArgument<bool> ( looping ),
                                Value = new InArgument<bool> ( Expression = false )
                            }
                        },
                    },
                    Catches =
                    {
                        new Catch<Exception>
                        {
                            Action = new ActivityAction<Exception>
                            {
                                Handler = new Sequence
                                {
                                    Activities =
                                    {
                                        new Assign
                                        {
                                            To = new OutArgument<int>(iterationCount),
                                            Value = new InArgument<int>
                                            {
                                                (ctx => iterationCount.Get(ctx) + 1)
                                            }
                                        },
                                        new If
                                        {
                                            Condition = new InArgument<bool>
                                            {
                                                env => iterationCount.Get(env) >=
                                                NumberOfRetries.Get(env)
                                            },
                                            Then = new Sequence()
                                        }
                                    }
                                }
                            }
                        }
                    }
                }
            };
        };
    }
}
```

Phew!

First, you defined a Body property of type Activity, which is the activity executed within the retry loop. Then define the RetryCount property, which is used to define the number of times the operation will be tried.

This custom activity derives directly from the Activity class and provides an implementation as a function. When a workflow is executed that contains this activity, it effectively executes the function, which provides a runtime execution path similar to the pseudo-code defined earlier. Within the constructor, create the local variables used by the activity and then construct a set of activities that matches the pseudo-code. The code for this example is also available in the 04_CustomActivities solution.

From the preceding code, you can infer that you can create workflows without XAML—there is no design experience (that is, you can't drag and drop activities to generate code). However, if code is what you prefer, there's no reason not to use it instead of XAML.

Now that you have the custom composite activity, you also need to define a designer. What's needed here is an activity that has a placeholder into which you can drop another activity. If you look at other standard activities, there are several that exhibit a similar behavior, such as the If and Pick activities. Ideally, you would like the activity to work in a similar manner to the built-in activities, so it's time to look at their implementations.

If you use Reflector to poke around inside the workflow libraries, you'll find a distinct lack of any designer XAML. This is because it's been compiled into the assemblies as a set of resources. You can use Reflector to look at these resources, and the current version (v7.5) includes the capability to decompile BAML resources so that you can read them.

In Reflector, load up the System.Activities.Presentation assembly, and then navigate to the Resources node in the treeview and open out System.Activities.Presentation.g.resources. This presents you with a list of all the BAML resources in the currently loaded assemblies, and you can then look at an appropriate sample to see some sample XAML.

The author used this method to learn about the XAML that was used for the built-in activities, which helped to construct the example for the Retry activity shown in Figure 45-11.

![](img/9fdff676649c44eb6299d9627f96c2c3_1471_0.png)

FIGURE 45-11

The key to this activity is the WorkflowItemPresenter class, which is used in the XAML to define the placeholder for the child activity. This is defined as follows:

```
<sap:WorkflowItemPresenter InDefaultContainer="True"
AllowedItemTypes="{x:Type sa:Activity}"
HintText="Drop an activity here" MinWidth="100" MinHeight="60"
Item="{Binding Path=ModelItem.Body, Mode=TwoWay}"
Grid.Column="1" Grid.Row="1" Margin="3">
```

This control is bound to the Body property of the Retry activity, and the HintText defines the help text shown when no child activity has been added to the control. The XAML also includes some styles used to show the expanded or contracted version of the designer—this ensures that the activity works the same way as the built-in activities. All the code and XAML for this example is available in the 04_CustomActivities solution.

## WORKFLOWS

Up to this point, the chapter has concentrated on activities but has not discussed workflows. A workflow is simply a list of activities, and indeed a workflow is just another type of activity. Using this model simplifies the runtime engine because the engine needs to know how to execute one type of object—that being anything derived from the Activity class.

You've already seen the WorkflowInvoker class, which can execute a workflow synchronously, but as mentioned at the time this is only one of the ways that a workflow can be executed. There are three different options for executing workflows, and each has different capabilities. Before getting into the other methods to execute workflows, you must delve into arguments and variables.

## Arguments and Variables

A workflow can be considered a program, and one of the facets of any programming language is the capability to create variables and pass arguments into and out of that program. Naturally, WF supports both constructs, and this section shows you how you can define both arguments and variables.

To begin, assume that the workflow processes an insurance policy, so a likely argument to pass to the workflow would be the policy ID. To define an argument to a workflow, you need to go into the Designer and click the Arguments button on the bottom left. This brings up a list of arguments defined for the workflow, as shown in Figure 45-12, and here you can also add your own.

| Name | Direction | Argument type | Default value |
|---|---|---|---|
| PolicyId | In | Int32 | Enter a VB expression |
| Create Argument | | | |

FIGURE 45-12

To define an argument, you need to specify the Name, Direction (which can be In, Out, or InOut) and the data type for that argument. You can optionally specify a default value, which will be used if the argument is not provided.

The direction of the argument is used to define whether the argument is expected as an input to the workflow, as an output from the workflow, or in the case of the InOut direction, as both an input and output.

The first section of this chapter described using the WorkflowInvoker class to execute a workflow. You can use several overrides of the Invoke method to pass arguments into the workflow. They are passed as a dictionary of name/value pairs, where the name must match the argument's name exactly—this match is
