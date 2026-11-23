
- Creating Functions at Runtime 221
- Summary 223

## CHAPTER 14: IMMUTABLE DATA 225

- The Problem with State 225
- State Safety 226
- Programwide State Safety 226
- Local Data State Safety 229
- Data Mutation 232
- Avoiding Mutation 233
- Bubble and Assign 235
- Reference Cells 236
- Passing by Reference 238
- Message Passing 238
- Performance Considerations 239
- Lists 239
- Arrays 242
- Sequences 242
- Tuples 243
- Records 243
- structs 243
- Summary 245

## CHAPTER 15: DATA TYPES 247

- Ambiguously Typed Data 247
- Failing Fast 248
- Specificity 248
- Option as an Example 249
- Encapsulating State in Types 249
- Avoiding Exceptions 251
- Data and State Flow 252
- Recursively Defined Data Types 253
- Summary 255

## CHAPTER 16: LIST PROCESSING 257

- Collection Abstractions 257
- Module Functions 258
- Collection Subsets 258
- filter 259
- partition 259

### Element Transformations 260

- map 260
- choose 262
- collect 262

### Accumulators 263

- reduce 264
- fold 265
- scan 266
- Summary 267

## CHAPTER 17: PIPELINING AND COMPOSITION 269

### Basic Composition and Pipelining 269

- Pipelining 270
- Composition 272

### Applying Pipelining and Composition 275

- From Loops to Pipelining 276
- From Pipelining to Composition 277
- Advanced Composition 278
- Summary 280

## PART IV: APPLICATIONS

## CHAPTER 18: C# 283

- Overview 283

### Calling C# Libraries from F# 284

- Simple Method Calling Scenarios 284
- C# Object Construction 285
- F#, C#, and null 286
- F# and C# Methods that Expect Delegates 287
- F# and C# Events 288
- F# to C# Summary 289

### Calling F# Libraries from C# 289

- Basics of Calling F# 290
- F# Tuples in C# Programs 290
- Dealing with F# Records from C# 291
- Passing Functions to F# Functions 292
- Dealing with F# Discriminated Unions from C# 292
- Working with F# Option Types from C# 293
- Rules of Thumb for Writing F# APIs 294
- Summary 295

## CHAPTER 19: DATABASES 297

- Overview 297
- Retrieving Data Using ADO.NET 298
- Creating a Database Connection 298
- Reading Data 299
- Filtering Data 300
- Insert, Update, and Delete 301
- F# and Object Relational Mapping 302
- Introducing F# Active Record (FAR) 303
- Reading Data 303
- Querying Data 304
- Adding Data 304
- Updating Data 305
- Deleting Data 305
- What Isn't Supported 306
- Coming Soon 306
- How FAR Works 306
- Dependencies 306
- Utility Routines 307
- Table Creation 308
- Query Processing 309
- Implementation of Other FAR Operations 314
- Summary 315

## CHAPTER 20: XML 317

- Overview 317
- F# and LINQ-to-XML 318
- Reading 318
- Querying 320
- Processing 322
- Writing 325
- Writing XML to Memory or Other Stream-Based Resources 325
- F# and XML DOM 325
- Reading 326
- Querying 327
- Processing 328
- Writing 329
- F#, XML, and Active Patterns 329
- Multi-case Active Patterns 330
- Partial-Case Active Patterns 336
- Summary 339

## CHAPTER 21: ASP.NET MVC 341

- Overview 341
- FORECAST'R — The World's Simplest Weather Forecast Site 342
- Modeling the Domain 343
- Creating a Repository 344
- Creating the Controller 349
- Creating Some View Helpers 351
- Creating the View 352
- Summary 355

## CHAPTER 22: SILVERLIGHT 357

- Overview 357
- Software Runtime and Developer Requirements 359
- Visual Studio Project Templates 360
- The Silverlight Application 361
- The F# Silverlight Library 363
- The Silverlight Toolkit 365
- Line Charts and Area Charts 365
- Designer Tools 366
- Data Binding 368
- Design Time Data Binding 368
- Programmatic Data Binding 371
- Calculating Moving Average 372
- Putting It All Together 373
- Summary 376

## CHAPTER 23: SERVICES 377

- Overview 377
- An F#-Based Weather Service 378
- The Service Contract 378
- Leveraging the Domain Model 380
- Writing the Service Controller 381
- Rendering Weather 381
- Helping the Service Controller 381
- Service Controller Implementation 382
- Service Implementation 383
- Implementing the Service Host 383
- **Consuming Services** 385
  - Generating a Service Stub 385
  - Writing the Service Consumer 388
- **Summary** 390
- *INDEX* 391

## PART 0

## Beginnings

## CHAPTER 1: Primer

### Primer

### WHAT'S IN THIS CHAPTER?

- Understanding strategies
- Reviewing Lambda calculus
- Inferring types
- Understanding mutability
- Creating your own bindings

Object-oriented programming has been with us for close to two decades, if not longer; its expressions of those concepts via the languages C# and Visual Basic, and the platform on which they run, the CLR, have been more recent, only since 2002. The community and eco-system around the object-oriented paradigm is vast, and the various traps and pitfalls around an object-oriented way of thinking has seen copious discussion and experience, and where disagreements occur, reasoned and heated debate. From its inception more than 40 years ago, through its exploration in languages invented yesterday, an object-oriented approach to languages has received the benefit of the attention of some of the smartest language and tool designers in the industry, and a highly permutational approach to ancillary features around the language, such as garbage collection, strong-versus-weak typing, compilation-versus-interpretation, and various hybrids thereof, full-fidelity metadata, parameterized types, and more; no stone, it seems, remains unturned.

One of the principal goals of an object-oriented language is the establishment of user-defined types (UDTs) that not only serve to capture the abstractions around the users' domain, but also the capability to reuse those types in a variety of different scenarios within the same domain without modification. Sometimes this domain is a business-flavored one — at the start of the 21st century these kinds of types were called business objects and later domain types. Sometimes the domain is an infrastructural one, such as presentation or communication, and these types are frequently collected together in a large bundle known as a framework or class library. And despite the relatively slow start that C++ class libraries saw during C++'s heyday, the combination of fast, cheap network access and volunteers willing to share their efforts has led to a proliferation of these infrastructural bundles that dwarfs anything the industry has seen before.

Unfortunately, despite the huge success of C++, Java, and .NET, the original premise of the object-oriented, that developers could take objects “off the shelf” and reuse them without modification, has yet to occur for anything but the infrastructural domain. Even in that domain, debate and duplication rages over subtle points of design that can only be changed by changing the underlying source code making up those infrastructural types.

More important, as the 20th century came to a close and the 21st loomed on the horizon, developers began to find “edges,” limitations to the object-oriented paradigm that saw no easy answer. These edges pushed the object-oriented community to amend its approach slightly, placing those objects into containers and relying on the container to provide a set of services that could not easily be captured by object-oriented methodology. These component containers, exemplified by the Enterprise Java Beans standard (and its later lighter-weight successor, Spring) and COM+/EnterpriseServices found some traction but were never wholly adored by the developers who used them.

In time, those containers were amended to take a more coarse-grained approach, seeking a certain degree of simplification to enable for a more interoperable capacity, and these new domain bundles received a new name: services. Although Service-Oriented Architecture (SOA) sounded an entirely new style of programming, developers seeking to take their traditional object-oriented concepts into the service-oriented realm found themselves struggling with even the simplest of designs.

Despite the guidance of well-honed discussions around object-oriented design (called design patterns at first, then later just patterns), the more developers sought to model their software after the reality of the businesses around them, the more they struggled to achieve the reusability promised to them. Coupled with this came the disputing realization that object languages had not only failed to produce that set of “Tinkertoys” that developers or users could just reuse off the shelf, but also that some domains defied some of the modeling characteristics of object languages entirely — some domains were just complicated and awkward to model in objects.

Then, subtly, a new problem emerged: the underlying hardware ceased its steady march of improved performance and instead began to respond to the beat of a different drum, that of multi-core. Suddenly, where programmers used to face problems in a single- or slightly-multi-threaded environment, now the hardware demanded that additional performance would come only from greater and greater parallelization of code. Where the object-oriented developers of the 20th century could assume that a single logical thread of execution would operate against their objects, the developers of the 21st century has to assume that many logical threads of execution will all be hammering on their objects simultaneously. The implication, that developers must now consider all possible interactions of multiple threads on every operation available on the types they define, continues to hang like a proverbial Sword of Damocles over the heads of object-oriented programmers even as the first decade of the new century came to a close.

This chapter attempts to demonstrate some of the technical challenges C# and Visual Basic developers (and, to a logical extent, their cousins and predecessors in Java and C++) have faced when using the object-oriented paradigm exclusively. In the beginning, challenges will be addressed with
