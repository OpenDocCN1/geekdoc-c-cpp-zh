
## Chapter 29 quiz solution

- 1. When should you use templates?
- A. When you want to save time
- B. When you want your code to go faster
- **C. When you need to write the same code multiple times with different types**
- D. When you need to make sure you can reuse your code later

- 2. When do you need to provide the type for a template parameter?
- A. Always
- B. Only when declaring an instance of a template class
- C. Only if the type cannot be inferred
- **D. For template functions, only if the type cannot be inferred; for template classes, always**

- 3. How does the compiler tell if a template parameter can be used with a given template?
- A. It implements a specific C++ interface
- B. You must specify the constraints when declaring the template
- **C. It tries to use the template parameter; if the type supports all required operations, it accepts it**
- D. You must list all valid template types when declaring the template

- 4. How is putting a template class in a header different from putting a regular class in a header file?
- A. There is no difference
- B. The regular class cannot have any of its methods defined in the header file
- **C. The template class must have all of its methods defined in the header file**
- D. The template class does not need a corresponding .cpp file, but the class does

- 5. When should you make a function a template function?
- A. From the beginning—you never know when you'll need to use the same logic for a different type, so you should always make template methods
- B. Only if you cannot cast to the types that the function currently requires
- **C. Whenever you just wrote nearly the same logic but for a different type with similar properties to the type used by the first function**
- D. Whenever two functions do “about” the same thing, and you can tweak the logic with a few extra Boolean parameters

- 6. When will you learn about most errors in your template code?
- A. As soon as you compile the template
- B. During the linking phase
- C. When you run your program
- **D. When you first compile code that instantiates the template**
