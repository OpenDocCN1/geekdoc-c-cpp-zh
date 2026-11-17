
## HANDS-ON START TO WOLFRAM MATHEMATICA®
and Programming with the Wolfram Language™

### SECOND EDITION

Cliff Hastings, Kelvin Mischo, Michael Morrison

WolframMedia
Champaign

## Table of Contents

Introduction vii

## Part I THE COMPLETE OVERVIEW 1

- Chapter 1 The Very Basics 3
- Chapter 2 A Sample Project in Mathematica 11
- Chapter 3 Input and Output 21
- Chapter 4 Word Processing and Typesetting 43
- Chapter 5 Presenting with Slide Shows 59
- Chapter 6 Fundamentals of the Wolfram Language 73
- Chapter 7 Creating Interactive Models with a Single Command 93
- Chapter 8 Sharing Mathematica Notebooks 115
- Chapter 9 Finding Help 125

## Part II EXTENDING KNOWLEDGE 133

- Chapter 10 2D and 3D Graphics 135
- Chapter 11 Visualizing Data 157
- Chapter 12 Styling and Customizing Graphics 179
- Chapter 13 Creating Figures and Diagrams with Graphics Primitives 213
- Chapter 14 Algebraic Manipulation and Equation Solving 233
- Chapter 15 Calculus 245
- Chapter 16 Differential Equations 261
- Chapter 17 Linear Algebra 271
- Chapter 18 Probability and Statistics 289
- Chapter 19 Importing and Exporting Data 305
- Chapter 20 Data Filtering and Manipulation 327
- Chapter 21 Working with Curated Data 359
- Chapter 22 Using Wolfram|Alpha Data in Mathematica 393
- Chapter 23 Statistical Functionality for Data Analysis 419
- Chapter 24 Creating Programs 437
- Chapter 25 Creating Parallel and GPU Programs 459

Index 477

## INTRODUCTION

## How to Use This Book

### Create Examples while Reading

This book is meant to be an active companion during the process of learning how to use Mathematica®. The main body of the text will certainly provide insights into how Mathematica works, but the examples should be retyped as a starting point for individual exploration. Each chapter contains discussion, tips and a description of Mathematica functionality, along with actual examples that serve as starting points. Each chapter ends with additional exercises to emphasize comprehension, which can be used as an assignment to students or simply to work through on your own.

No matter what format this book is viewed in, it is recommended that readers have Mathematica on the desktop or Mathematica Online™ immediately accessible to type the examples and work through the exercises. It is recommended that readers work through the book, they save a new file for each chapter in Wolfram Notebook™ format (.nb), either locally or in the Wolfram Cloud™, for future reference.

> Any text in this type of styled box is meant to be a tip by the authors. The advice is meant to pass along experience gained from teaching thousands of people how to use Mathematica.

### Part I: The Complete Overview Is Required Reading

All new Mathematica users should work through chapters one through nine first to obtain the necessary basis of knowledge for the rest of the book. These chapters will be of value to intermediate Mathematica users by filling in gaps in knowledge that can result from using Mathematica only for a narrowly defined set of tasks, or by broadening the horizons of users who may have learned Mathematica from an older version.

### Part II: Extending Knowledge Is Suggested Reading

Once Part I: The Complete Overview is finished, the rest of the chapters can be read in order as a complete book or can be read in the order that most appeals to the reader.

**Chapter 1: The Very Basics** is designed to give you experience with typing commands in Mathematica. Knowing what commands to use and when to use those commands will be discussed in subsequent chapters; the purpose of the first chapter is simply to provide initial practice and immersion in using Mathematica.

**Chapter 2: A Sample Project in Mathematica** is meant to show the scope of Mathematica and how it can be applied to quickly explore a real-world problem. The goal of the chapter is not to understand the details of the commands but rather the thought process for building upon each step, and the process of working toward an interesting final result. Subsequent chapters will explain the individual commands in much more detail. They will provide the necessary building blocks of knowledge to create similar analyses while using Mathematica fluidly and fluently.

### Mathematica on the Desktop and Mathematica Online

This book is about Mathematica and is primarily written from the perspective of using Mathematica on a desktop computer. A different product, Mathematica Online, provides a way to use Mathematica via a web browser, and it can also be used to follow along with the book's examples. This book is written from the perspective of using Mathematica on the desktop, so there may be times when the process for doing something, like navigating a menu, may not be exactly the same as the process in Mathematica Online. For cases where there are dramatic differences between the desktop version of Mathematica and Mathematica Online—such as working with slide shows, stylesheets, palettes and parallel computing—the text contains notes to make the reader aware of these differences. For the vast majority of examples, however, there will be no difference in entering the commands in Mathematica on the desktop or Mathematica Online.

### Getting Access to Mathematica

If you do not currently have access to Mathematica, you can request a trial license from the Wolfram website at www.wolfram.com/mathematica/trial and use that to work along with the book.

## Part I

## The Complete Overview

## CHAPTER 1

## The Very Basics

### First Interactions with Mathematica

Although Mathematica has functionality that spans many specialized areas, knowledge of the entire software package is not required to get started. Often it is the simple things in Mathematica that are the most impressive, especially when users are starting out.

Subsequent chapters in this book will explain why commands in Mathematica produce certain output and will also explain the scope of the system. This chapter is designed to be used as practice, since by typing commands into Mathematica, one can become acquainted with the workflow. Many people learn by doing, and this is the precise spirit of this chapter, which will provide some repetition to make the other chapters in the book more meaningful.

A common theme in this book is that Mathematica uses the Wolfram Language, and Wolfram Language commands all follow the same rules. A certain intuition develops for these rules, making it easy to apply commands to new situations. This chapter will help explain some commands and give some brief general descriptions to aid in developing this intuition.

Launch Mathematica and create a new notebook by clicking the File menu, choosing New and then selecting Notebook. A blank document with a horizontal cursor will appear. This is called a notebook. The horizontal cursor means that Mathematica is ready to be given a command. Type 10! to enter a calculation. When finished, evaluate the command by pressing Shift+Enter. Alternatively, inputs can be evaluated by pressing the Enter key on the numeric keypad if the keyboard being used has such a keypad. Mathematica will take the input, perform the designated operation and return the result of 3,628,800. Once a command has finished, the mouse or arrow keys can be used to place the cursor below the result, at which time Mathematica is ready to receive a new command. With these brief instructions, recreate the following examples.

> If you get stuck during this section, it might be easier to watch a video of someone else typing commands into Mathematica and to mirror those actions. You can visit the Wolfram website (wolfram.com/hostm) to watch the Hands-on Start to Mathematica video series, which is a subset of the content of this book. In fact, this book was written in response to requests from people who watched the videos and wanted a more thorough introduction.
