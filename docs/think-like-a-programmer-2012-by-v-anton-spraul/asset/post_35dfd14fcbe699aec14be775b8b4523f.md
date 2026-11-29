
## 5 SOLVING PROBLEMS WITH CLASSES 111

- Review of Class Fundamentals ......... 112
- Goals of Class Use ................... 113
- Encapsulation ........................ 114
- Code Reuse ........................... 114
- Dividing the Problem ................. 115
- Information Hiding ................... 115
- Readability .......................... 117
- Expressiveness ....................... 117
- Building a Simple Class .............. 118
- Problem: Class Roster ................ 118
- The Basic Class Framework ............ 119
- Support Methods ...................... 122
- Classes with Dynamic Data ............ 125
- Problem: Tracking an Unknown Quantity of Student Records ... 126
- Adding a Node ........................ 128
- Rearranging the List ................. 130
- Deep Copy ............................ 133
- Destructor ........................... 134
- The Big Picture for Classes with Dynamic Memory ............ 139
- Mistakes to Avoid .................... 140
- The Array Class ...................... 140
- Single-Taskers ....................... 141
- Exercises ............................ 141

## 6 SOLVING PROBLEMS WITH RECURSION 143

- Review of Recursion Fundamentals ..... 144
- Head and Tail Recursion .............. 144
- Problem: How Many Parrots? ........... 144
- Approach 1 ........................... 145
- Approach 2 ........................... 146
- Problem: Who's Our Best Customer? .... 148
- Approach 1 ........................... 149
- Approach 2 ........................... 151
- The Big Recursive Idea ............... 152
- Problem: Computing the Sum of an Array of Integers ... 153
- Common Mistakes ...................... 155
- Too Many Parameters .................. 155
- Global Variables ..................... 156
- Applying Recursion to Dynamic Data Structures ... 158
- Recursion and Linked Lists ........... 158
- Problem: Counting Negative Numbers in a Singly Linked List ... 159
- Recursion and Binary Trees ........... 160
- Problem: Find the Largest Value in a Binary Tree ....... 162
- Wrapper Functions .................... 163
- Problem: Find the Number of Leaves in a Binary Tree .... 163
- When to Choose Recursion ............. 165
- Arguments Against Recursion .......... 166
- Problem: Display a Linked List in Order ........................ 168
- Problem: Display a Linked List in Reverse Order ................ 168
- Exercises .................................................... 170

## 7 SOLVING PROBLEMS WITH CODE REUSE ........................ 171

- Good Reuse and Bad Reuse ....................................... 172
- Review of Component Fundamentals ............................... 173
  - Code Block ................................................... 173
  - Algorithms ................................................... 173
  - Patterns ..................................................... 174
  - Abstract Data Types .......................................... 175
  - Libraries .................................................... 175
- Building Component Knowledge ................................... 176
- Exploratory Learning ........................................... 176
- Problem: The First Student ..................................... 177
- As-Needed Learning ............................................. 180
- Problem: Efficient Traversal ................................... 180
- Choosing a Component Type ...................................... 188
- Component Choice in Action ..................................... 189
- Problem: Sorting Some, Leaving Others Alone .................... 189
- Comparing the Results .......................................... 193
- Exercises ...................................................... 193

## 8 THINKING LIKE A PROGRAMMER .............................. 195

- Creating Your Own Master Plan .................................. 196
- Playing to Your Strengths and Weaknesses ....................... 196
- Putting the Master Plan Together ............................... 202
- Tackling Any Problem ........................................... 203
- Problem: Cheating at Hangman ................................... 204
  - Finding a Way to Cheat ....................................... 205
  - Required Operations for Cheating at Hangman .................. 206
  - Initial Design ............................................... 208
  - Initial Coding ............................................... 210
  - Analysis of Initial Results .................................. 217
- The Art of Problem Solving ..................................... 218
- Learning New Programming Skills ................................ 219
  - New Languages ................................................ 219
  - New Skills ................................................... 222
  - New Libraries for a Language You Already Know ................ 223
  - Take a Class ................................................. 223
- Conclusion ..................................................... 224
- Exercises ...................................................... 225

## INDEX ........................................................ 227

## ACKNOWLEDGMENTS

No book is truly the work of one author, and I've received lots of help on *Think Like a Programmer*.

I'm grateful to everyone at No Starch Press, especially Keith Fancher and Alison Law, who edited, shaped, and shepherded the book through its production. I must also thank Bill Pollock for his decision to sign me up in the first place—I hope he is as pleased with the result as I am. The folks at No Starch have been unfailingly kind and helpful in their correspondence with me. I hope one day to meet them in person and see to what degree they resemble their cartoon avatars on the company website.

Dan Randall did a wonderful job as technical editor. His numerous suggestions beyond the technical review helped me strengthen the manuscript in many areas.

On the home front, the most important people in my life, Mary Beth and Madeline, provided love, support, and enthusiasm—and, crucially, time to write.

Finally, to all the students of programming I've had over the years: Thank you for letting me be your teacher. The techniques and strategies described in this book were developed through our joint efforts. I hope we've made the journey easier for the next generation of programmers.

## INTRODUCTION

![](img/c6c9f30cfd237a8095f8d8c075510e72_14_0.png)

Do you struggle to write programs, even though you think you understand programming languages? Are you able to read through a chapter in a programming book, nodding your head the whole way, but unable to apply what you've read to your own programs? Are you able to comprehend a program example you've read online, even to the point where you could explain to someone else what each line of the code is doing, yet you feel your brain seize up when faced with a programming task and a blank screen in your text editor?

You're not alone. I taught programming for over 15 years, and most of my students would have fit this description at some point in their instruction. We will call the missing skill problem solving, the ability to take a given problem description and write an original program to solve it. Not all programming requires extensive problem solving. If you're just making minor modifications to an existing program, debugging, or adding testing code, the programming may be so mechanical in nature that your creativity is never tested. But all programs require problem solving at some point, and all good programmers can solve problems.

Problem solving is hard. It's true that a few people make it look easy—the "naturals," the programming world's equivalent of a gifted athlete, like Michael Jordan. For these select few, high-level ideas are effortlessly translated into source code. To make a Java metaphor, it's as if their brains execute Java natively, while the rest of us have to run a virtual machine, interpreting as we go.

Not being a natural isn't fatal to becoming a programmer—if it were, the world would have few programmers. Yet I've seen too many worthy learners struggle too long in frustration. In the worst cases, they give up programming entirely, convinced that they can never be programmers, that the only good programmers are those born with an innate gift.

Why is learning to solve programming problems so hard?

In part, it's because problem solving is a different activity from learning programming syntax and therefore uses a different set of mental "muscles." Learning programming syntax, reading programs, memorizing elements of an application programming interface—these are mostly analytical "left brain" activities. Writing an original program using previously learned tools and skills is a creative "right brain" activity.

Suppose you need to remove a branch that has fallen into one of the rain gutters on your house, but your ladder isn't quite long enough for you to reach the branch. You head into your garage and look for something, or a combination of things, that will enable you to remove the branch from the gutter. Is there some way to extend the ladder? Is there something you can hold at the top of the ladder to grab or dislodge the branch? Maybe you could just get on the roof from another place and get the branch from above. That's problem solving, and it's a creative activity. Believe it or not, when you design an original program, your mental process is quite similar to that of the person figuring out how to remove a branch from the gutter and quite different from that of a person debugging an existing for loop.

Most programming books, though, focus their attention on syntax and semantics. Learning the syntax and semantics of a programming language is essential, but it's only the first step in learning how to program in that language. In essence, most programming books for beginners teach how to read a program, not how to write one. Books that do focus on writing are often effectively "cookbooks" in that they teach specific "recipes" for use in particular situations. Such books can be quite valuable as time savers, but not as a path toward learning to write original code. Think about cookbooks in the original sense. Although great cooks own cookbooks, no one who relies upon cookbooks can be a great cook. A great cook understands ingredients, preparation methods, and cooking methods and knows how they can be combined to make great meals. All a great cook needs to produce a tasty meal is a fully stocked kitchen. In the same way, a great programmer understands language syntax, application frameworks, algorithms, and software engineering principles and knows how they can be combined to make great programs. Give a great programmer a list of specifications, turn him loose with a fully stocked programming environment, and great things will happen.
