```
}
// ... inside setup()
this.resetForm();
```

We can also remove this line from the end of main.js as we don't need to hide the form at the start of the game anymore:

```
view.hide(view.response);
```

Next we need to update the ask() function to the following:

```
ask(name){
console.log('ask() invoked');
if(this.questions.length > 2) {
shuffle(this.questions);
this.question = this.questions.pop();
const options = [this.questions[0].realName,
↪ this.questions[1].realName, this.question.realName];
shuffle(options);
const question = 'What is ${this.question.name}'s real
↪ name}';
view.render(view.question,question);
view.render(view.response,view.buttons(options));
} else {
this.gameOver();
}
}
```

First of all, this needs to check if the quiz.questions.length property is greater than 2, rather than 0, as we need at least three possible options in our array of questions in order to ask a question and present three possible answers. Then we shuffle the array of questions and select a question as before.