the server) exchange messages across the network, the code that you write looks like you are simply calling some procedure inside a single application. And as we will go through the examples in this chapter, you will see how this works.

# Structure

In this chapter, we will go through the usage of gRPC on ASP.NET Core 7. We will cover the following topics:

+   * gRPC overview
+   * Setting up gRPC server
+   * Setting up gRPC client
+   * Overview of gRPC data types

# Objectives

By the end of this chapter, you will have learned how to enable the gRPC communication framework on both the client and the server. You will have also learned the fundamentals of Protobuf, which is the message serialization protocol that gRPC uses.

# Prerequisites

To follow this chapter, you will need the following:

+   * A machine running either Windows, MacOS, or Linux OS
+   * .NET 7 SDK
+   * A suitable IDE or a code editor
+   * Being familiar with C# fundamentals

If you do not have any of the preceding listed dependencies installed already, you can use the setup instruction provided in Chapter 1: Getting Familiar with .NET 7 Application Structure, which also provides a recap of C# fundamentals.

# gRPC overview

gRPC was initially created by Google and used as one of its internal transport mechanisms. But, in 2016, it was released as an open-source communication framework. Since then, it has been adopted by a variety of programming languages and software platforms making it highly standardized. Therefore, almost any popular programming language has its implementation.