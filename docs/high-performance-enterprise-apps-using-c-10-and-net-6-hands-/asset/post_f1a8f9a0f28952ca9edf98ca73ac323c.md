
benchmarking is in place, we can then use it to measure new developments, updates, or changes in the future.

As mentioned earlier, a benchmark must be repeatable. This means that if the response times vary too much with each iteration of a test, the system performance should be benchmarked. Response time needs to be stable amongst different load conditions.

Some guidelines to follow when benchmarking include the following:

- Running a benchmark test at least 10 times instead of just once.
- Ensure response times are stable in all load conditions.
- Never trust small performance improvements, like 5%. This will cause the benchmarking test to be performed more than is necessary.

Let us have a look at some benefits of benchmarking.

## Benefits of benchmark testing

The benefits include the following:

- How well an application or a website is performing with respect to competitors' applications or websites?
- How do different customers experience the response time and availability of a site or app?
- It ensures that applications and websites comply with standards and best practices.
- Allows to figure out the mistakes to be avoided.

## Phases of benchmark testing

There are ultimately four different phases involved in benchmark testing. They are as follows:

- Planning phase
- Analysis phase
- Integration phase
- Action phase

Let us have a look at each, respectively.

## Planning phase

In the planning phase, we should identify and prioritize the various standards and requirements, decide on benchmark criteria and define the benchmark test process.

## Analysis phase

In this phase, we should identify the root causes of errors in order to improve quality; then, we should set goals for test processes.

## Integration phase

Here, we should share the outcomes with the concerned parties to get approval and establish functional goals.

## Action phase

As the name implies, in the action phase, we have to develop a test plan and documentation. We should also implement the actions specified in the previous phases and monitor their progress. Finally, we have to run the processes continuously.

## Creating a benchmark test plan

A benchmark test plan follows the next few steps given as follows:

- Scale the workload
- Invoking the workload
- Collect measures for benchmark testing
- Store measures for benchmark testing
- Define the time span required for a test process
- Prepare a backup plan in the event of test case failure

## Components of benchmark testing

There are essentially three main components of benchmark testing, and these are as follows:

- **Workload specifications**: This determines the type and frequency of requests to be submitted to the system being tested.
- **Specifications of metrics**: This determines what element must be measured, for example, download speed.
- **Specification of measurement**: This determines how to measure the specified elements to find appropriate values.

## Benchmarking architecture components

The following is a list of the components of any benchmarking architecture:

- **Benchmarks**: An application or website that has various scenarios to benchmark.
- **Server**: An application or website which queues jobs that can run custom websites or applications to be benchmarked.
- **Client**: An application or website that queues jobs to create custom client loads on an application or website.
- **Driver**: A command-line application that can enqueue server and client jobs and display the results locally.

## Successful benchmark testing

In order to run a successful benchmark test, consider the following facts:

- Ensure that all software components are in working condition
- Ensure that the operating system and its supporting drivers work accurately
- Close all unneeded processes and applications running in the background before testing

There are a few different types of benchmarks that you may want to establish; they include the following:

- **Load Benchmarking**: These tests are used to establish how a system will behave under a specific load. This would be the amount of traffic that the programs or sites anticipate seeing on a certain day. Load benchmarking will help to establish the benchmark for application performance.

- **Stress benchmarking**: These tests allow developers to understand the limits of a system and help them to determine whether it is built to work with the current load and the expected load in the future.
- **Endurance benchmarking**: Endurance benchmarking looks for any leaks that occur. This is usually due to memory usage or performance degradation. Endurance benchmarking helps to model a significant load on a system for an extended period of time and test performance into the future.
- **Spike benchmarking**: Spike benchmarking tests how a system will perform if there is an unexpected change in loads.
- **Breakpoint benchmarking**: These tests look at how far a system can be pushed until it breaks.

## Benchmarking code with BenchmarkDotNet

First, what is BenchmarkDotNet?

## BenchmarkDotNet explained

BenchmarkDotNet is a powerful, lightweight, and user-friendly open-source .NET library that transforms methods in a program or website into benchmarks. It then tracks those methods and provides insights into the performance data captured.

BenchmarkDotNet works in both .NET Framework and .NET Core applications and is used by Mono, ASP.NET Core, ML.NET, Entity Framework Core, .NET Core runtime, and libraries, Roslyn, .NET Docs, and TensorFlow.NET, to name a few projects.

## Benefits of using BenchmarkDotNet

Some benefits of using BenchmarkDotNet are as follows:

- Simplicity
- Automation
- Reliability

Here is a quick overview of each of the points:

- **Simplicity:** Performance experiments can be designed using the simple APIs of BenchmarkDotNet. For instance, to compare benchmarks with each other, mark one of the benchmarks as the baseline, causing it to be compared to all the other benchmarks.

- **Automation:** In order to have reliable benchmarks, they require a lot of benchmark code, for example, repeating sections of code. Mistakes happen, especially with repetitive code may end up messing up the measurements. This is where BenchmarkDotNet comes in. Besides this, BenchmarkDotNet can also perform advanced tasks such as measuring the managed memory traffic and printing disassembly listings of benchmarks.

- **Reliability:** The BenchmarkDotNet library protects us from the most common benchmarking pitfalls, such as deciding the number of method invocations and the number of actual iterations. This is due to its statistical metrics, including numerous heuristics, checks, hacks, and tricks, making the results more reliable.

## Benchmark Config

BenchmarkDotNet Config comprises the following:

- **Jobs**: Set of characteristics that describe the way to run the benchmarks.

- **Columns**: Columns in the summary table

- **Exporters**: Enables exporting results of the benchmark in various formats such as CSV, HTML, and markdown.

- **Loggers**: Enable logging of the results of benchmarks.

- **Diagnosers**: Attaches to the benchmarkers to retrieve useful information.

- **ToolChains**: Contains the app generator, builder, and executor; these can include Roslyn and DotNet CLI.

- **Analyzers**: Analyzes summaries of each benchmark and produces appropriate warnings wherever necessary.

- **Validators**: Validates each benchmark before its execution and produces validation errors.

- **Filters**: Gives the choice of choosing only some and not all of the benchmarks specified.

- **Orderers**: Enables customization of the order of benchmark results in summary.

## Using BenchmarkDotNet

To use BenchmarkDotNet in Visual Studio, make use of the following steps:

- Open Visual Studio.
- Create a new Console App (.NET Core) in C#.
- Name the application `Benchmarking_Ex`, for example.
- Install the BenchmarkDotNet NuGet package by selecting `Project | Manage NuGet packages`.
- Search for `BenchmarkDotNet` and install the package, as shown in `figure 8.1`:

![](img/edfb5378285ba909749703ad118a8778_118_0.png)

*Figure 8.1: BenchmarkDotNet NuGet package*

- Add a new class and name it `TestClass`.
- Edit the `TestClass` to resemble the following code listing:

```
using System;
using System.Collections.Generic;
using System.Linq;
using BenchmarkDotNet.Attributes;
using BenchmarkDotNet.Running;
namespace Benchmarking_Ex
```
