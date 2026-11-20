
- LITERALS OF RAW 137
- STANDARD USER-DEFINED LITERALS 140
- STRING HELPER 141
- TEXT HELPER 148
- Loading This Helper 148
- Available Functions 148
- TYPOGRAPHY ASSIST 152
- Available Functions 152
- URL HELPER 153
- Loading This Helper 154
- Available Functions 154
- XML HELPER 159
- Loading This Assistant 159
- STD::STRING 161
- String Operations Include 162
- *Functions for Input* 162
- Functions of Capacity 164
- Iterator Methods 166
- Functions Manipulation 167
- LIBRARY FORMATTING 170
- STRING SYNTAX FOR DESIGN FORMAT 172
- Some of the Benefits Include 173
- EXTENSIBILITY 175
- SAFETY 176
- LOCALE SUPPORT 176
- POSITIONAL ARGUMENTS 176

- PERFORMANCE 177
- BINARY FOOTPRINT 178
- NULL-TERMINATED STRING VIEW 178
- FORMAT STRING SYNTAX 180
- FORMAT SPECIFICATION
- MINI-LANGUAGE 181
- FORMATTING FUNCTIONS 187
- FORMATTING ARGUMENT 188
- FORMATTING ARGUMENT VISITATION 190
- CLASS TEMPLATE arg_store 191
- CLASS TEMPLATE basic_args 191
- FUNCTION TEMPLATE make_args 193
- FORMATTING CONTEXT 193
- FORMATTING BUFFER 194
- FORMAT STRING 195
- USER-DEFINED TYPES 195
- ERROR REPORTING 196

## Chapter 4 • Exploring C++ Functions 197

- WHAT IS THE DEFINITION OF A DEFAULTED FUNCTION? 198
- WHAT ARE THE LIMITATIONS OF MAKING FUNCTIONS DEFAULT? 199
- DELETED FUNCTION 201
- WHAT ARE THE BENEFITS OF REMOVING FUNCTIONS EXPLICITLY? 204

## WHAT IS LAMBDAS? 204

- Expressions Using a Lambda 205
- Functor or Function Object 205
- Lambdas vs. Functors 207

## THE FUNCTION OF A CALLBACK 208

## PASSING LAMBDAS AS ARGUMENTS 210

- The STL Method, Using a Template 210
- Use the std::function 211

## STANDARD TEMPLATE LIBRARY

## ALGORITHM 211

## ALGORITHMS FOR MANIPULATION 217

## VARIADIC FUNCTION 220

## EXPRESSIONS 222

- Expressions of Many Kinds 223
- Primary Expressions 224
- *The Following Are Some Examples of Primary Expressions* 225
- Variadic Templates and Ellipsis 225
- Postfix Expressions 227
- Arguments Both Formal and Informal 227
- Unary Operators in Expressions 229
- Binary Operators in Expressions 230
- Expressions That Never Change 231

## FOLD EXPRESSIONS 232

- There Are Two Options 234

- Unary Folds 235
- Binary Folds 236
- Folding Over a Comma 237
- FRIEND KEYWORD 238
- Function 238
- Method 239
- Friend Class 240
- OVERLOADING A FUNCTION 241
- OVERLOADING OF FUNCTION TEMPLATES 242
- What Is Legitimate Overloading of a Function Template? 242
- FUTURES AND PROMISES 243
- Classes for Asynchronous Operations 248
- C++ HIGHER ORDER FUNCTIONS 248
- Higher-Order Functions Provide the Following Advantages 251
- The Function Initialization Is the First Line 251
- IMPLEMENTATION MAP 252

## CHAPTER 5 • Memory Management in C++ 257

- MEMORY MANAGEMENT 258
- What Is the Purpose of Memory Management? 259
- Operators for Memory Management 259
- THE NEW OPERATOR'S BENEFITS 259
- NEW OPERATOR IN C++ 260
- DELETE OPERATOR 260

- IS IT PERMISSIBLE FOR A MEMBER FUNCTION TO TELL YOU TO REMOVE SOMETHING? ... 261
- Allocating Memory in a Dynamic Way ... 262
- Arrays' New and Delete Operators ... 264
- Objects' New and Delete Operators ... 266
- IN C++, MALLOC() VS NEW ... 267
- So, What's New? ... 267
- What Exactly Is Malloc()? ... 269
- Differences Between Malloc() and New()? ... 271
- PROCESS MEMORY ... 273
- Operating System Memory Management ... 273
- What Is Main Memory? ... 274
- What Is Memory Management? ... 274
- Why Is Memory Management Necessary? ... 275
- Space for Logical and Physical Addresses ... 275
- Loading Methods: Static and Dynamic ... 276
- Linking, Both Static and Dynamic ... 276
- SWAPPING ... 277
- CONTIGUOUS MEMORY ALLOCATION ... 277
- Memory Allocation ... 278
- Multiple Partition Allocation ... 278
- Fixed Partition Allocation ... 279
- First Fit ... 279

- Best Fit 280
- Worst Fit 281
- FRAGMENTATION 281
- Internal Fragmentation 282
- External Fragmentation 282
- PAGING 282
- WHAT ARE OBJECTS IN MEMORY? 282
- OBJECT IN C++ 283
- CUSTOM MEMORY MANAGEMENT 284
- CUSTOM MEMORY ALLOCATION 286
- SMART POINTERS AND MEMORY MANAGEMENT 286

## CHAPTER 6 • Preprocessing and Compilation 293

- THREE STEPS PROCESS 295
- COMPILATION OF A BASIC C++ PROGRAM 298
- PREPROCESSOR DIRECTIVES IN C++ 300
- Preprocessor Directives 300
- WHAT IS ENABLE_IF? 304
- When Should We Utilize It? 305
- enable_if_all/enable_if_any 306
- is_detected 307

## WITH A VAST VARIETY OF CHOICES FOR OVERLOAD RESOLUTION 309

- enable_if Class 312

## TO BUILD A MEMBER FUNCTION CONDITIONALLY, USE std::enable_if 316

## USING ENABLE_IF TO COMPILE CLASSES AND FUNCTIONS ON A CONDITIONAL BASIS 318

- Making Preparations 318
- How Does It Work? 319
- How Does It Work? 321

## ATTRIBUTES IN C++ 324

- The Purpose of Attributes in C++ 324

## SINCE C++11, THE FOLLOWING HAS CHANGED 336

## DIFFERENCES BETWEEN C++ AND C# CHARACTERISTICS 338

## ATTRIBUTES IN METADATA 339

## PROVIDING METADATA TO THE COMPILER WITH ATTRIBUTES 341

- How To Do It 341
- How Does It Work? 343

## CHAPTER 7 • Coroutines and Lazy Generators 347

## WHAT ARE C++ COROUTINES? 348

- co_await 349
- Restrictions 351
- Execution 351

## HEAP ALLOCATION 354

- Promise 355
- How May a Coroutine Acquire Its Promise Object Within Counter? 355
- co_await 359
- co_wait expr 360
- The Coroutine Return Object Is As Follows 363
- co_yield 364
- co_return Operator 366

## WHAT ARE GENERATORS? 371

- Generic Generators 371
- Greedy Generator 375
- Lazy Generator 376
- std::generator: Ranges Synchronous Coroutine Generator 377
- Motivation 378
- Design 378
- Header 379
- Value Type Can Be Specified Separately 379
- Recursive Generator 380
- elements_of 384

## SYMMETRIC TRANSFER 385

- What Is the Best Way to Store the Delivered Value in a Promise Type? 386
- Support for Allocators 387
- Is It Possible to Postpone Adding Allocator Support for Later? 388

- EXPERIENCE AND IMPLEMENTATION 389
- PERFORMANCE AND BENCHMARKS 389
- COMPILING CODE WITH COROUTINES 390
- HANDLES FOR COROUTINES 390
- COROUTINES AND C++ FOR EFFECTIVE ASYNC 390
- MEETING THE NEEDS OF ASYNC COMPLETION 395
- HOW TO MAKE THEM ASYNC OBJECTS 400
- APPRAISAL, 405
- INDEX, 417

## About the Editor

**Sufyan bin Uzayr** is a writer, coder, and entrepreneur with more than a decade of experience in the industry. He has authored several books in the past, pertaining to a diverse range of topics, ranging from History to Computers/IT.

Sufyan is the Director of Parakozm, a multinational IT company specializing in EdTech solutions. He also runs Zeba Academy, an online learning and teaching vertical with a focus on STEM fields.

Sufyan specializes in a wide variety of technologies, such as JavaScript, Dart, WordPress, Drupal, Linux, and Python. He holds multiple degrees, including ones in Management, IT, Literature, and Political Science.

Sufyan is a digital nomad, dividing his time between four countries. He has lived and taught in universities and educational institutions around the globe. Sufyan takes a keen interest in technology, politics, literature, history, and sports, and in his spare time, he enjoys teaching coding and English to young students.

Learn more at sufyanism.com.

![](img/6312487c8ce3fb913104d4340b9e93e8_22_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## Introduction to C++

## IN THIS CHAPTER

- > Getting to know the history of C++
- > Learning about uses and features
- > Installation of C++

C++ is a programming language that gives programs a reasonable construction and works with code reuse, reducing improvement costs. C++ is a convenient programming language that might be utilized to make applications that sudden spike in demand for various frameworks. C++ is fun and primary language to learn. C++ was made by Danish PC researcher Bjarne at Bell Labs in 1979 as an augmentation of the C language; he looked for a quick and adaptable language tantamount to C that additionally
