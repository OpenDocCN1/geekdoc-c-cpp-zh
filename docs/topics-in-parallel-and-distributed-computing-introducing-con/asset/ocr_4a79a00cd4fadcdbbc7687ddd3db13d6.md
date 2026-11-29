```
y = 1; // line B
}
void g() {
int a = y; // line C
int b = x; // line D
assert(b -> a);
}
}
```

Volatile fields are typically used only by concurrency experts. They can be convenient when concurrent code is sharing only a single field. Usually with more than one field you need critical sections longer than a single memory access, in which case the right tool is a lock, not a volatile field.

# A more likely example

Since the previous discussion focused on a strange and unmotivated example (who would write code such as f and g?), this section concludes with a data-race example that would arise naturally.

Suppose we want to perform some expensive iterative computation—for example, rendering a really ugly monster for a video game—until we have achieved a perfect solution or another thread informs us that the result is “good enough” (it is time to draw the monster) or no longer needed (the video-game player has left the room with the monster). We could have a Boolean stop field that the expensive computation checks periodically:

```
class MonsterDraw {
boolean stop = false;
void draw(...) {
while(!stop) {
... keep making uglier ...
}
...
}
}
```

Then one thread would execute draw and other threads could set stop to true as necessary. Notice that doing so introduces data races on the stop field. Even though this programming approach is wrong, with most Java implementations it will probably work. But if it does not, it is the programmer’s fault. Worse, the code might work for a long time, but when the Java implementation changes or the compiler is run with different pieces of code, the idiom might stop working. Most likely what would happen is the draw method would never “see” that stop was changed, and it would not terminate.

The simplest “fix” to the code above is to declare stop volatile. However, many concurrency experts would consider this idiom poor style and would recommend learning more about Java’s thread library, which has built-in support for having one thread “interrupt” another one. Java’s concurrency libraries are large with built-in