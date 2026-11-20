```
66   for (int i = 0; i < buffer.length; i++) {
67      System.out.print("--- ");
68   }
69
70   System.out.printf("%n   ");
71
72   for (int i = 0; i < buffer.length; i++) {
73      if (i == writeIndex && i == readIndex) {
74         System.out.print(" WR"); // both write and read index
75      }
76      else if (i == writeIndex) {
77         System.out.print(" W "); // just write index
78      }
79      else if (i == readIndex) {
80         System.out.print(" R "); // just read index
81      }
82      else {
83         System.out.print("    "); // neither index
84      }
85   }
86
87   System.out.printf("%n%n");
88
89   }
```

Fig. 23.18 | Synchronizing access to a shared three-element bounded buffer. (Part 3 of 3.)

Line 4 initializes array buffer as a three-element int array that represents the circular buffer. Variable occupiedCells (line 6) counts the number of elements in buffer that contain data to be read. When occupiedCells is 0, the circular buffer is empty and the Consumer must wait—when occupiedCells is 3 (the size of the circular buffer), the circular buffer is full—and the Producer must wait. Variable writeIndex (line 7) indicates the next location in which a value can be placed by a Producer. Variable readIndex (line 8) indicates the position from which the next value can be read by a Consumer. CircularBuffer’s instance variables are all part of the class’s shared mutable data, thus access to all of these variables must be synchronized to ensure that a CircularBuffer is thread safe.

**CircularBuffer Method blockingPut** CircularBuffer method blockingPut (lines 11–30) performs the same tasks as in Fig. 23.16, with a few modifications. The loop at lines 17–20 of Figs. 23.18 determines whether the Producer must wait (i.e., all buffer cells are full). If so, line 18 indicates that the Producer is waiting to perform its task. Then line 19 invokes method wait, causing the Producer thread to release the CircularBuffer’s lock and wait until there’s space for a new value to be written into the buffer. When execution continues at line 22 after the while loop, the value written by the Producer is placed in the circular buffer at location writeIndex. Then line 25 updates writeIndex for the next call to CircularBuffer method blockingPut. This line is the key to the buffer’s circularity. When writeIndex is incremented past the end of the buffer, the line sets it to 0. Line 27 increments occupiedCells, because there’s now one more value in the buffer that the Consumer can read. Next, line 28 invokes method displayState (lines 55–88) to update the output with the value pro-