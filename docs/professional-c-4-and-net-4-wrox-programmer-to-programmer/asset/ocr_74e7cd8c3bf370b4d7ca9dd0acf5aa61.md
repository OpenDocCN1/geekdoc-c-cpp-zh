```
=> NumberOfRetries.Get(env)),
 Then = new Rethrow()
 )
 )
 )
 )
 )
 )
 );
 }
 }
```

Phew!

First, we've defined a Body property of type Activity — this will be the activity that is executed within the retry loop. Then we've defined the RetryCount property, which is used to define the number of times the operation will be tried.

This custom activity derives directly from the Activity class and provides the implementation as a function. When a workflow is executed that contains this activity, it will effectively execute the function, which provides a runtime execution path similar to the pseudo-code defined earlier. Within the constructor, we create the local variables used by the activity and then construct a set of activities that matches the pseudo-code. The code for this example is also available in the 04_CustomActivities solution.

From the preceding, you'll also be able to infer that we can create workflows without XAML — there is no design experience (that is, you can't drag and drop activities to generate code); however, if code is what you prefer, then there's no reason not to use it instead of XAML.

Now that you have the custom composite activity, you'll also need to define a designer. What's needed here is an activity that has a placeholder into which you can drop another activity. If you look at other standard activities, there are several that exhibit a similar behavior, such as the If and Pick activities. Ideally, you would like the activity to work in a similar manner to the built-in activities, so it's time to look at their implementations.

If you use Reflector to poke around inside the workflow libraries, you'll find a distinct lack of any designer XAML. This is because it's been compiled into the assemblies as a set of resources. You can use Reflector to look at these resources, but first you need to download the BAML viewer add-on. This decompiles the binary BAML format and produces text, so you can use it to view the XAML used by the standard activities. To find the BAML viewer, search for "Reflector BAML viewer" online, and you'll soon find it.

When you have the add-in loaded in Reflector, load up the System.Activities.Presentation assembly, and then click the BAML Viewer item on the Tools menu. This will then present you with a list of all the BAML resources in the currently loaded assemblies, and you can then look at an appropriate sample in order to see some sample XAML.

![](bbox=[0.7, 0.7, 0.95, 0.82])

FIGURE 44-11

I used this method to learn about the XAML that was used for the built-in activities, and this helped me to construct the example for the Retry activity shown in Figure 44-11.

The key to this activity is the WorkflowItemPresenter class, which is used in the XAML to define the placeholder for the child activity. This is defined as follows:

```
<ns:WorkflowItemPresenter x:DefaultContainer="True"
 AllowItemType="x:Type sa:Activity"
 HintText="Drop an activity here" MinWidth="100" MinHeight="60"
 Item="{Binding Path=ModelItem.Body, Mode=TwoWay}"
 Grid.Column="1" Grid.Row="1" Margin="2">
```