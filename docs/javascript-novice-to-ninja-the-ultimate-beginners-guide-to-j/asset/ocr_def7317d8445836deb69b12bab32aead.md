# # Quiz Ninja Project

Our quiz is shaping up nicely, but it's getting a little boring always answering the questions in the same order. Let's use the random() function that we created in this chapter to shake things up a bit. We can use it to make the questions appear at random, rather than just asking them in the order in which they appear in the array. We'll do this by mixing up the array of questions that we select the question from. Because the pop() method always removes the last element in an array, this will mean the question selected will always be selected at random.

Our first task is to add the random() function near the top of main.js:

```
```javascript
function random(a,b=1) {
// if only 1 argument is provided, we need to swap the
// values of a and b
if (b == 1) {
    [a,b] = [b,a];
}
return Math.floor((b-a+1) * Math.random()) + a;
}
```
```

Now we need to create a shuffle() function. This will take an array and change the position of each element. Add the following function declaration underneath the random() function:

```
```javascript
function shuffle(array) {
for (let i = array.length; i; i--) {
    let j = random(i)-1;
    [array[i - 1], array[j]] = [array[j], array[i - 1]];
}
}
```
```

This function uses a for loop and iterates backwards through the array, selecting a random element to swap each element with. This ensures that the array gets completely shuffled.