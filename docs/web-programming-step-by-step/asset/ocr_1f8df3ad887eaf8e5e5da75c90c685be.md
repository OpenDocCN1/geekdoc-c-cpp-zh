# The Animal Game

Think of an animal, then let me guess it!

![](bbox=[0.2, 0.13, 0.72, 0.26])

Figure 12.10 Page appearance with ability to answer questions

# 12.5.3 End-of-Game and Adding Polish

The game as written so far mostly works, but it crashes and burns when we reach the bottom of the data tree. After several questions have been asked and Yes or No has been clicked several times, eventually the page displays an error as shown in Figure 12.11.

![](bbox=[0.25, 0.4, 0.73, 0.53])

Figure 12.11 Ajax error on animal game page

The problem is that eventually the server has asked enough yes/no questions that it's ready to make a guess about what animal the user is from the server has a different format before: It contains an answer element rather than question, yes, and no elements. The format is the following, first shown in Example 12.40:

```
<node id="23428">
    <answer>God</answer>
</node>
```

When an "answer" XML response like this is sent back to the browser, our JavaScript code is trying to access an element with tag name question, but no such element exists. Our code needs to be modified to handle this end-of-game case. When we receive an answer XML response, we should ask the user if this answer is his/her animal. Based on the user's response, we should display whether the computer won or lost the game.

We'll need to modify our displayQuestion function to treat question XML responses differently than answer XML responses. The easy way for us to do this is to use the XML DOM to check whether the response contains a question element or an answer element. Currently our function requests an array of elements with tag name "question" and saves element [0] of this array into a variable named question. If the XML is actually an answer, there will be no elements with tag name "question", so the variable question's value will be undefined. We can test whether it is defined by using the variable question itself as the test in an if statement. Recall that if question is a