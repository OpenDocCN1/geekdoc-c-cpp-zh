![](bbox=[0.23, 0.11, 0.85, 0.34])

FIGURE 3.5 One of the possible outcomes, resulting from having two threads modify a bank account object, without any means of coordination. The read and write operations to the balance field are numbered in the sequence they occur. The value stored back by operation #4 eliminates the change done by #3, placing the object in a wrong state (should be 11,000 and not 11,500).

consisting of a string (for the holder's name) and a double (for the balance), then one of the possible outcomes of having the two threads run at the same time is shown in Fig. 3.5. It is important to stress that this is one possible outcome, with the account updated correctly being another. The problem is that there is no way to predict the outcome of maintaining an account in this fashion.

Fig. 3.5 illustrates a race condition that is caused by a data race. The race qualifier in both names hints to the contention between threads for access to shared data. A data race occurs when two or more threads access the same memory location and at least one of those accesses is a write. This constitutes a problem as uncoordinated modifications can lead to data corruption.

A race condition on the other hand is an abnormal program behavior caused by dependence of the result on the relative timing of events in the program. A race condition can exist even if there is no data race and the opposite is also true, i.e., a data race can exist without producing a race condition.

Data races can be eliminated by forcing data operations to be atomic, but this is not sufficient for eliminating race conditions, especially if operations involve complex data structures whose consistency goes beyond atomic access to their individual data members. To illustrate these points further, let us assume that the deposit method shown in Fig. 3.5 became:

Listing 3.6: Pseudocode of a method that has a race condition but not a data race.

```
void deposit(double amount)
{
    double temp;
    atomic{ temp = this->balance; }
```