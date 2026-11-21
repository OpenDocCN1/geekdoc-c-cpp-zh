+   - printing,
+   - mail merging, and
+   - PDF generation.

After performing each requested task, the second thread should wait for a new request to be sent to it. Make sure that the first thread does not have to wait for the second thread to finish before making new requests.

8. A popular bakery has a baker that cooks a loaf of bread at a time and deposits it on a counter. Incoming customers pick up a loaf from the counter and exit the bakery. The counter can hold 20 loaves. If it is full the baker stops baking bread. If it is empty, a customer waits. Use semaphores to solve the coordination problem between the baker and the customers.

9. Because of customer demand, the bakery owner is considering the following enhancements to his shop:
a. Increase the capacity of the counter to 1000.
b. Hire three more bakers.
Modify the solution of the previous exercise to accommodate these changes.
Which is the easiest to implement?

10. A bank account class is defined as follows:

```
class BankAccount {
protected:
    double balance;
    string holderName;
public:
    double getBalance();
    void deposit(double);
    void withdraw(double, int); // the highest the second ←
    argument, the higher the priority of the request
};
```

Write the implementation of the three methods given above so that withdraw operations are prioritized: if there are not enough funds in the account for all, the withdrawals must be done in order of priority regardless if there are some that can be performed with the available funds. You can assume that the priority level in the withdraw method is by default equal to 0 and that it is upper-bounded by a fixed constant MAXPRIORITY.

11. The IT department of a big corporation is equipped with five high-speed printers that are used by a multitude of threads. The threads are part of the same accounting process. Each of the threads is supposed to perform the following (pseudocode) sequence in order to print out any material:

```
...
printerID = get_available_printer();
// print printerID printer
releasePrinter(printerID);
...
```