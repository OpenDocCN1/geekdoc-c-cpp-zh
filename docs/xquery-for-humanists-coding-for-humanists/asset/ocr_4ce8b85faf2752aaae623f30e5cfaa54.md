| $pos | Window | Duplicate? |
| --- | --- | --- |
| 1 | This is | false() |
| 2 | is a | false() |
| 3 | a a | true() |
| 4 | a test | false() |
| 5 | test of | false() |
| 6 | of of | true() |
| 7 | of windowing | false() |

Indeed, our tumbling window expression evaluates to

```
<duplicate position="3"></a>/duplicate>
<duplicate position="6"></of>/duplicate>
```

which lines up with the `true()` cells in our table above. What could you use these results for? You might imagine creating an application to highlight the duplicated words in the sequence and offer to automatically cull one. But we'll leave these as exercises for the reader. For now, the point is just to demonstrate how tumbling windows function.

# 7.3.3 Sliding Windows

Besides the tumbling window, there is another kind of window, the sliding window. Whereas a tumbling window provides a discrete series of windows, a sliding window permits windows to overlap. In other words, if you use a sliding window, items in your tuple stream can show up more than once in your results. Why would you want that?

Let's imagine that you're exploring linguistic patterns in a digital corpus. You'd like to apply a method called n-gram analysis, which looks at patterns of contiguous letters or words. We'll focus on words. (Google's NGram Viewer uses this technique to visualize word frequency patterns in Google Books.) When you carry out an n-gram analysis, you need to select how many contiguous letters or words you'll examine. An n-gram analysis that looks at patterns of two contiguous items is called a bi-gram,