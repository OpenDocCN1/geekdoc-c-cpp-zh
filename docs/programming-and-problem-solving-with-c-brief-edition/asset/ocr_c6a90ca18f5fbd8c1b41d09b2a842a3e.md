```
const string BLACK = "*********"; // Define a line of a black square
const string WHITE = "         "; // Define a line of a white square

int main ()
{
   string whiteRow; // A row beginning with a white square
   string blackRow; // A row beginning with a black square
   int loopCount = 0; // A loop counter initialized to zero

   // Create a white-black row by concatenating the basic strings
   whiteRow = WHITE + BLACK + WHITE + BLACK +
              WHITE + BLACK + WHITE + BLACK;
   // Create a black-white row by concatenating the basic strings
   blackRow = BLACK + WHITE + BLACK + WHITE +
              BLACK + WHITE + BLACK + WHITE;

   while (loopCount < 4)
   {
      // Print four counts of white-black/black-white
      { // Print five white-black rows
         cout << whiteRow << endl;
         cout << whiteRow << endl;
         cout << whiteRow << endl;
         cout << whiteRow << endl;
         cout << whiteRow << endl;
      } // Print five black-white rows
      { // Print five black-white rows
         cout << blackRow << endl;
         cout << blackRow << endl;
         cout << blackRow << endl;
         cout << blackRow << endl;
         cout << blackRow << endl;
      } loopCount++;
   }

   return 0;
}
```

# Event-Controlled Loops

Several kinds of event-controlled loops exist: sentinel controlled, end-of-file controlled, and flag controlled. In all of these loops, the termination condition depends on some event occurring while the loop body is executing.

# Sentinel-Controlled Loops

Loops are often used to read in and process long lists of data. Each time the loop body is executed, a new piece of data is read and processed. Often a special data value, called a sentinel or trailer value, is used to signal the program that no more data remains to be processed. Looping continues as long as the data value read is not the sentinel; the loop stops when the program recognizes the sentinel. In other words, reading the sentinel value is the event that controls the looping process.