# Introduction

Welcome to the world of modular Java!

Building and deploying monolithic applications is a thing of the past. Applications that are composed of several smaller, well-defined modules are a much better way to go. By hiding design and implementation details that are likely to change behind a stable API, each module is easier to maintain, test, and understand. This ultimately affects the overall maintainability and testability of the whole application.

Unfortunately, as of Java 6, Java's built-in facilities for modularity are severely limited. Imperative instructions are modularized into methods, which are then modularized into classes. Classes can be further collected into packages, which offer a weak form of modularization. But that's where Java modularity ends. Java offers no means for modularizing classes or packages of classes into coarse-grained modules.

Where Java falls short, OSGi steps in. OSGi is a framework specification¹ that brings modularity to the Java platform. In this book we're going to see how OSGi can enable development of well-defined, loosely coupled modules that can be assembled into complete applications.

But before we get too carried away, let's get a feel for the type of problem that OSGi solves by listening in on a conversation between two co-workers on their way to lunch.

1. You can download the OSGi framework and service compendium specifications from http://www.osgi.org/Specifications/HomePage.