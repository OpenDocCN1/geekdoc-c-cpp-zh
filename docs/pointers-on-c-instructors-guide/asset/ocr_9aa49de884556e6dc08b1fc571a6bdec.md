# 8.1 Questions

+   2. No, the second one is the same as array[i] + j due to the precedence of the operators.

+   3. The assignment is illegal, as the pointer it attempts to compute is off the left end of the array; the technique should be avoided for this reason. Nevertheless, it will work on most machines.

+   4. 
+   ```
+   char    buffer[SIZE];
+   char    *front, *rear;
+   ...
+   front = buffer;
+   rear = buffer + strlen( buffer ) - 1;
+   while( front < rear ){
+       if( *front != *rear )
+           break;
+       front++;
+       rear--;
+   }
+   if( front >= rear ){
+       printf( "It is a palindrome\n" );
+   }
+   ```

+   This question borders on entrapment! If you try and get fancy like this:
+   ```
+   if ( *front++ != *rear-- )
+       break;
+   ```

+   the program can fail because the test after the loop ends is no longer valid. This is a good example of the discussion surrounding the statement “experienced C programmers will have little trouble with the pointer loop...”

+   6. This depends on the machine. Borland C++ for the 80x86 family produces results similar to the 68000 code shown in the text. Some RISC machines have been shown to produce better code with try1 than with try5; this is because RISC architectures do not implement the fancy addressing modes that the *x++ expression exploits.