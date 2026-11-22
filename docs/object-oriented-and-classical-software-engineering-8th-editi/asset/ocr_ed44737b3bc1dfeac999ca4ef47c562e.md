# FIGURE 7.24 C++ method queueHandler implemented using abstract data type of Figure 7.17.

```
class SchedulerClass
{
   ...
   public:
      void queueHandler ( )
      {
         int
            JobQueueClass   job1, job2;
            JobQueueClass   highPriorityQueue;
            JobQueueClass   mediumPriorityQueue;
            JobQueueClass   lowPriorityQueue;

         //  some statements

         highPriorityQueue.initializeJobQueue ( );
         //  some more statements

         mediumPriorityQueue.addJobToQueue ( job1 );
         //  some more statements

         job2 = lowPriorityQueue.removeJobFromQueue ( );
         //  some more statements

      }  // queueHandler

   } // class SchedulerClass
```

Figure 7.24 shows how this abstract data type may be utilized in C++ for the three job queues of the operating system. Three job queues are instantiated: highPriorityQueue, mediumPriorityQueue, and lowPriorityQueue. (The Java version differs only in the syntax of the data declarations of the three job queues.) The statement highPriorityQueue.initializeJobQueue ( ) means "apply method initializeJobQueue to data structure highPriorityQueue," and similarly for the other two statements.

Abstract data types are a widely applicable design tool. For example, suppose that a product to be implemented in which a large number of operations have to be performed on rational numbers, that is, numbers that can be represented in the form n/d, where n and d are integers, d ≠ 0. Rational numbers can be represented in a variety of ways, such as two elements of a one-dimensional array of integers or two attributes of a class. To implement rational numbers in terms of an abstract data type, a suitable representation for the data structure is chosen. In Java, it could be defined as shown in Figure 7.25, together with the various operations that can be performed on rational numbers, such as constructing a rational number from two integers, adding two rational numbers, or multiplying two rational numbers. (The problems induced by public attributes such as numerator and denominator in Figure 7.25 will be fixed in Section 7.6.) The corresponding C++ implementation differs in the placement of the reserved word public. Also, an ampersand is needed when an argument is passed by reference.

Abstract data types support both data abstraction and procedural abstraction (Section 7.4.1). In addition, when a product is modified, it is unlikely that the abstract data types will be changed; at worst, additional operations may have to be added to an abstract data type. Therefore, from both the development and the maintenance viewpoints, abstract data types are an attractive tool for software producers.