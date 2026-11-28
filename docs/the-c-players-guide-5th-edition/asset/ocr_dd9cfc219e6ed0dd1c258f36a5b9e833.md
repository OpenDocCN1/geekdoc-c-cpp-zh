+   - Make the method `int RandomlyRecreate(string word)`. It should take the string's length and generate an equal number of random characters. It is okay to assume all words only use lowercase letters. One way to randomly generate a lowercase letter is `(char)('a' + random.Next(26))`. This method should loop until it randomly generates the target word, counting the required attempts. The return value is the number of attempts.

+   - Make the method `Task<int> RandomlyRecreateAsync(string word)` that schedules the above method to run asynchronously (`Task.Run` is one option).

+   - Have your main method ask the user for a word. Run the `RandomlyRecreateAsync` method and await its result and display it. **Note:** Be careful about long words! For me, a five-letter word took several seconds, and my math indicates that a 10-letter word may take nearly two years.

+   - Use `DateTime.Now` before and after the async task runs to measure the wall clock time it took. Display the time elapsed (Level 32).

# Challenge Many Random Words 50 XP

Await is impressed with what you did in the last challenge but thinks it could be better. “Why not generate ‘hello’ and ‘world’ in parallel?” he asks. “You do that, and I’ll let you take this medallion off of me.”

# Objectives:

+   - Modify your program from the previous challenge to allow the main thread to keep waiting for the user to enter more words. For every new word entered, create and run a task to compute the attempt count and the time elapsed and display the result, but then let that run asynchronously while you wait for the next word. You can generate many words in parallel this way. **Hint:** Moving the elapsed time and output logic to another `async` method may make this easier.