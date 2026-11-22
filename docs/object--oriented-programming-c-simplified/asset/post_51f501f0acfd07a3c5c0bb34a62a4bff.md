
255. The keyword **public** is an *access specifier* that allows *nonmember functions* access to *member functions* and *member variables* of its class.

256. Creating a class via **public inheritance** means that we are going to let outside functions treat an object of the derived class as an object of the base class. That is, any function that takes a base class object as a parameter will accept a derived class object in its place. All of the public *member functions* and public data items (if there are any) in the base class are accessible to the outside world via a derived class object as well. Contrast with *private inheritance*.

257. **Push** means to add another value to a stack.

258. A **put pointer** holds the address of the next byte in the output area of an *ostream* - that is, where the next byte will be stored if we use `<<` to write data into the stream.

259. **RAM** is an acronym for Random Access Memory. This is the working storage of a computer, where data and programs are stored while we're using them.

260. **Recursion**: see *recursion*.

261. A **reference** is an identifier that acts as another name for an existing variable rather than as an independent variable. Changing a reference therefore affects the corresponding variable. In this book, we use references only for passing arguments to functions.

262. A **reference argument** is another name for a variable from a *calling function* rather than an independent variable in the *called function*. Changing a reference argument therefore affects the corresponding variable in the calling function. Compare with *value argument*.

263. The **reference-counting idiom** is a mechanism that allows one object (the "reference-counted object") to be shared by several other objects (the "client objects") rather than requiring a separate copy for each of the client objects.

264. A **register** is a storage area that is on the same chip as the *CPU* itself. Programs use registers to hold data items that are actively in use; data in registers can be accessed within the time allocated to instruction execution rather than the much longer times needed to access data in *RAM*.

265. **Regression testing** means running a modified program and verifying whether previously working functionality is still working.

266. A **regular member function** is any member function that is not in any of the following categories:
- constructor,
- destructor,
- the assignment operator, operator = .

267. A *derived class* inherits all regular member functions from its *base class*.

268. A **retrieval function** is a function that retrieves data that may have been previously stored by a *storage function* or that may be generated when needed by some other method such as calculating according to a formula.

269. A **return address** is the *memory address* of the next *machine instruction* in a *calling function*. It is used during execution of a *return statement* in a *called function* to transfer execution back to the correct place in the calling function.

270. A return statement is used by a called function to transfer execution back to the calling function. The return statement can also specify a value of the correct return type for the called function. This value is made available to the calling function to be used for further calculation. An example of a return statement is return 0;, which returns the value 0 to the calling function.

271. A return type tells the compiler what sort of data a called function returns to the calling function when the called function finishes executing. The return value from main is a special case; it can be used to determine what action a batch file should take next.

272. A return value is the value returned from a called function to its calling function. ROM is an abbreviation for Read-Only Memory. This is the permanent internal storage of a computer, where the programs needed to start up the computer are stored. As this suggests, ROM does not lose its contents when the power is turned off, as contrasted with RAM.

273. Run time means “while a (previously compiled) program is being executed”.

274. The run-time type of a variable is the type that variable has when the program is being executed. In the presence of polymorphism, this type may differ from the type with which the variable was declared at compile time.

275. A scalar variable has a single value (at any one time); this is contrasted with a vector or an array, which contains a number of values, each of which is referred to by its index.

276. The scope of a variable is the part of the program in which the variable can be accessed. The scopes with which we are concerned are local, global, and class; see local scope, global scope, and class scope for more details.

277. A selection expression is the part of a switch statement that specifies an expression used to select an alternative section of code.

278. A selection sort is a sorting algorithm that selects the highest (or lowest) element from a set of elements (the “input list”) and moves that selected element to another set of elements (the “output list”); the next highest (or lowest) element is then treated in the same manner. This operation is repeated until as many elements as desired have been moved to the output list.

279. A short is a type of integer variable that can represent a whole number. With most current C++ compilers, a short occupies 2 bytes of storage and therefore can represent a number in either the range -32768 to 32767 (if signed) or the range 0 to 65535 (if unsigned).

280. The short-circuit evaluation rule governs the execution of the || and && operators. See || and && for details.

281. A side effect is any result of calling a function that persists beyond the execution of that function other than its returning a return value. For example, writing data to a file is a side effect.

282. The signature of a function consists of its name and the types of its arguments. In the case of a member function, the class to which the function belongs is also part of its signature. Every function is uniquely identified by its signature, which is what makes it possible to have more than one function with the same name. This is called function overloading.

283. A signed char is a type of integer variable. See char for details.

284. A signed int is a type of integer variable. See int for details.

285. A signed long is a type of integer variable. See long for details.

286. A signed short is a type of integer variable. See short for details.

287. A signed variable can represent either negative or positive values. See char, short, int, or long for details.

288. Slicing is the partial assignment that occurs when a derived class object is assigned to a base class variable. This term is used because in such an assignment only the base class part of the derived class object is assigned while the other fields are “sliced off”.

289. Software refers to the nonphysical components of a computer, the ones you cannot touch. If you can install it on your hard disk, it’s software. Examples include a spreadsheet, a word processor, and a database program.

290. Source code is a program in a form suitable for reading and writing by a human being.

291. Source code file: see implementation file.

292. Source code module: see implementation file.

293. The space character is one of the nonprinting characters (or nondisplay characters) that control the format of displayed or printed information.

294. Special constructor: a constructor used in the implementation of a polymorphic object to prevent an infinite recursion during construction of that object.

295. The square brackets, [ and ], are used to enclose an array or vector index, which selects an individual element of the array or vector. Also see [ and ].

296. A stack is a data structure with characteristics similar to those of a spring-loaded plate holder such as you might see in a cafeteria. The last plate deposited on the stack of plates will be the first one removed when a customer needs a fresh plate; similarly, the last value deposited (pushed) onto a stack is the first value retrieved (popped).

297. The stack pointer is a dedicated register. It is used to keep track of the address of the most recently pushed value on the stack.

298. Standard library: See C++ standard library, C standard library.

299. A starting expression is the part of a for statement that is executed once before the controlled block of the for statement is first executed. It is often used to initialize an index variable to 0 so that the index variable can be used to refer to the first element of an array or vector. See for statement for an example.

300. A statement is a complete operation understood by the C++ compiler. Each statement ends with a semicolon (;).

301. A static member function is a member function of a class that can be called without reference to an object of that class. Such a function has no this pointer passed to it on entry and therefore cannot refer to normal (non-static) member variables of the class.

302. A static member variable is a member variable of a class that is shared among all objects of that class. This is distinct from the treatment of the normal (non-static) member variables of the class. Each object of a class has its own set of normal member variables.
