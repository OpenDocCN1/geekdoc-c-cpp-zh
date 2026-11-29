# LISTING 11-5: Program.cs (CodedHelloWorkflow)

```
using System;
using System.Activities;
using System.Activities.Statements;
using System.Collections.Generic;

namespace CodedHelloWorkflow
{
    class Program
    {
        static void Main(string[] args)
        {
            var arguments = new Dictionary<string, object>
            {
                {"Message", "Hello from WF 4.0"}
            };
            IDictionary<string, object> output =
                WorkflowInvoker.Invoke(new HelloWorkflow(), arguments);
            Console.WriteLine("Workflow output:");
            Console.WriteLine(output["Result"]);
        }
    }
    internal class HelloWorkflow : Activity
    {
        public InArgument<string> Message { get; set; }
        public OutArgument<string> Result { get; set; }
        public HelloWorkflow()
        {
            var temp = new Variable<string>("temp");
            Implementation = () =>
                new Sequence
                {
                    DisplayName = "Hello Workflow",
                    Variables = { temp },
                    Activities =
                    {
                        new WriteLine { Text = "The workflow has started" },
                        new Assign<string>
                        {
                            To = new OutArgument<string>(temp),
                            Value = new InArgument<string>(ctx =>
                                Message.Get(ctx) +
                                " " +
                                Message.Get(ctx))
                        },
                        new WriteLine { Text = new InArgument<string>(ctx =>
                            temp.Get(ctx)) },
                        new Assign<string>
                        {
                            To = new OutArgument<string>(temp),
                            Value = new InArgument<string>(ctx => temp.Get(ctx) +
                                " (" + DateTime.Now.ToString("HH:mm:ss") + ")")
                        },
                    },
                };
        }
    }
}
```