# CHAPTER 9
gRPC on
ASP.NET Core

# Introduction

There are many ways for your services to communicate over the network. There is a REST protocol that allows you to submit HTTP requests against a Web API endpoint, as we have covered in Chapter 6: Web Application Types on .NET. You can also define a more strongly typed message schema by using SOAP. You can use GraphQL and add some advanced querying capabilities.

Although all these communication mechanisms are good for the purposes they have been designed for, they have a major disadvantage. They operate over HTTP/1.1. This means that the new capabilities of HTTP/2 and HTTP/3 are not available to them. For example, none of these mechanisms can have the same level or performance as a mechanism that relies on a more recent version of the HTTP protocol.

But there is a communication framework that takes advantage of the latest HTTP/2 and HTTP/3 features while abstracting away their implementation complexity, called gRPC. It is widely used by software developers across most languages and platforms. Since 2019, it has been a first-class citizen of ASP.NET Core, meaning that it is available as an official extension to ASP.NET Core.

The RPC part of gRPC stands for remote procedure calls. And this sufficiently explains what the technology does. Even though different pieces of software (the client and