
## GRADLE BUILD AUTOMATION HANDBOOK

### Hot Recipes for Gradle Automation

![](img/84aa7bc24ae5892800693acb8ed5f008_0_0.png)

ANDRES CESPEDS

Java Code Geeks

## Gradle Build Automation Handbook

## Contents

### 1 Gradle “Hello World” Tutorial .................................................................... 1

- 1.1 What is Gradle? .................................................................................... 1
- 1.2 Why Gradle? I really need a build tool? .................................................... 1
- 1.3 Downloading Gradle ................................................................................ 1
- 1.4 Setting environment variables .................................................................... 2
- 1.5 Hello World! Gradle ................................................................................ 4
- 1.6 Gradle JVM Options ................................................................................ 5
- 1.7 Gradle Basic Concepts .............................................................................. 5
- 1.8 Working with Gradle Tasks ........................................................................ 7
  - 1.8.1 Default Tasks ...................................................................................... 7
  - 1.8.2 Task Dependency ................................................................................. 8
  - 1.8.3 Abbreviated Task Execution .................................................................... 8
- 1.9 Conclusions ............................................................................................ 8
- 1.10 Download the Gradle Scripts ...................................................................... 8

### 2 Gradle Properties: Build and Configuration Example .................................... 9

- 2.1 Why should we use Gradle Properties? ........................................................ 9
- 2.2 What do we need? ...................................................................................... 9
- 2.3 Types of Gradle’s Properties ....................................................................... 9
  - 2.3.1 System Properties ................................................................................. 9
- 2.4 Project Properties .................................................................................... 13
  - 2.4.1 Gradle’s Properties, hello! .................................................................... 13
  - 2.4.2 Custom Project Properties in Script ........................................................ 14
  - 2.4.3 Setting Properties in Command Line ........................................................ 15
  - 2.4.4 Setting Properties using an external file ................................................ 15
- 2.5 Key Points .............................................................................................. 16
- 2.6 Download the Gradle Scripts ...................................................................... 16

### 3 Gradle GWT Integration Example ......... 17

- 3.1 Introduction to Gradle GWT Integration ......... 17
  - 3.1.1 Gradle Plugins ......... 17
  - 3.1.2 Dependency Management ......... 17
  - 3.1.3 Source Sets (Java Plugin) ......... 18
- 3.2 What do we need? ......... 18
- 3.3 Environment Configuration ......... 18
  - 3.3.1 Gradle's Installation ......... 18
  - 3.3.2 Eclipse Gradle & GWT Plugins ......... 19
  - 3.3.3 Install and Configure GWT SDK ......... 21
- 3.4 Creating GWT Project ......... 22
- 3.5 Setting Gradle in GWT Project ......... 24
- 3.6 GWT Gradle Build Script (Step by step) ......... 25
  - 3.6.1 Plugins and Dependencies ......... 26
  - 3.6.2 Gradle GWT Integration (Building and assembling) ......... 26
- 3.7 Running the Example ......... 27
- 3.8 Key Points ......... 29
- 3.9 Download the Eclipse Project ......... 30

### 4 Gradle SourceSets Example ......... 31

- 4.1 Introduction to Gradle SourceSets ......... 31
  - 4.1.1 What is a Gradle SourceSet? ......... 31
- 4.2 What do we Need? ......... 31
- 4.3 Environment Configuration ......... 31
- 4.4 Creating a Gradle Project ......... 32
- 4.5 Generated build.gradle (New SourceSet Definition) ......... 33
- 4.6 SourceSet's Properties ......... 35
- 4.7 Assembling SourceSets in JAR Files ......... 36
- 4.8 Creating SourceSet Documentation ......... 39
- 4.9 Testing ......... 39
- 4.10 Final Build Gradle SourceSet Script ......... 40
- 4.11 Key Points ......... 41
- 4.12 Download the Eclipse Project ......... 41

### 5 Gradle OSGi Plugin Example: BNDTools Bundle Integration ......... 42

- 5.1 Introduction to Gradle and OSGi Integration ......... 42
  - 5.1.1 Basic Concepts ......... 42
- 5.2 What do we need? ......... 42
- 5.3 Environment Configuration ......... 43
- 5.4 Creating OSGi Project . . . . . . . . . . . . . . . . . . . . . . 43
- 5.5 Deploying OSGi Project . . . . . . . . . . . . . . . . . . . . . . 48
- 5.6 Gradle Integration . . . . . . . . . . . . . . . . . . . . . . . . 49
- 5.7 Running Gradle OSGi Integration . . . . . . . . . . . . . . . . . . 51
- 5.8 Testing Gradle OSGi . . . . . . . . . . . . . . . . . . . . . . . . 51
- 5.9 Key Points . . . . . . . . . . . . . . . . . . . . . . . . . . . . 52
- 5.10 Download the Eclipse Project . . . . . . . . . . . . . . . . . . . 53

### 6 Gradle Wrapper Example . . . . . . . . . . . . . . . . . . . . . . . 54

- 6.1 What's Gradle Wrapper? . . . . . . . . . . . . . . . . . . . . . . 54
- 6.2 What we need to start? . . . . . . . . . . . . . . . . . . . . . . 54
- 6.3 Environment Configuration . . . . . . . . . . . . . . . . . . . . . 54
- 6.4 Creating Wrapper Script . . . . . . . . . . . . . . . . . . . . . . 54
- 6.5 Using Gradle Wrapper . . . . . . . . . . . . . . . . . . . . . . . 56
- 6.6 Key Points . . . . . . . . . . . . . . . . . . . . . . . . . . . . 56
- 6.7 Download the Eclipse Project . . . . . . . . . . . . . . . . . . . . 56

### 7 Gradle NetBeans Example . . . . . . . . . . . . . . . . . . . . . . . 57

- 7.1 Why use Gradle in NetBeans IDE? . . . . . . . . . . . . . . . . . . 57
- 7.2 Requirements . . . . . . . . . . . . . . . . . . . . . . . . . . . 57
- 7.3 Installing the Gradle Plugin in NetBeans IDE . . . . . . . . . . . . 57
- 7.4 How to Start using Gradle in NetBeans? . . . . . . . . . . . . . . . 58
- 7.5 Create your first Gradle Project . . . . . . . . . . . . . . . . . . 59
- 7.6 Testing Gradle Project . . . . . . . . . . . . . . . . . . . . . . . 62
- 7.7 Key Points . . . . . . . . . . . . . . . . . . . . . . . . . . . . 63
- 7.8 Download the NetBeans Project . . . . . . . . . . . . . . . . . . . 63

### 8 Gradle War Plugin (& Tomcat) Example . . . . . . . . . . . . . . . . . 64

- 8.1 Introduction to Gradle War Plugin . . . . . . . . . . . . . . . . . . 64
- 8.2 What we need to start? . . . . . . . . . . . . . . . . . . . . . . . 64
- 8.3 Environment Configuration . . . . . . . . . . . . . . . . . . . . . . 64
- 8.4 Create Java Web Application . . . . . . . . . . . . . . . . . . . . . 65
- 8.5 Using Gradle WAR Plugin . . . . . . . . . . . . . . . . . . . . . . . 66
- 8.6 Running Example . . . . . . . . . . . . . . . . . . . . . . . . . . 67
- 8.7 Deploying WAR File . . . . . . . . . . . . . . . . . . . . . . . . . 68
- 8.8 Key Points . . . . . . . . . . . . . . . . . . . . . . . . . . . . 70
- 8.9 Download the Eclipse Project . . . . . . . . . . . . . . . . . . . . 70

## Copyright (c) Exelixis Media P.C., 2016

All rights reserved. Without limiting the rights under copyright reserved above, no part of this publication may be reproduced, stored or introduced into a retrieval system, or transmitted, in any form or by any means (electronic, mechanical, photocopying, recording or otherwise), without the prior written permission of the copyright owner.
