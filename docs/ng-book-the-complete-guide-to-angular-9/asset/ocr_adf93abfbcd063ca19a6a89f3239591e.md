```
data.forEach( line => {
  console.log(line.toUpperCase())
});
```

One important feature of the => syntax is that it shares the same this as the surrounding code. This is **important** and different than what happens when you normally create a function in JavaScript. Generally when you write a function in JavaScript that function is given its own this. Sometimes in JavaScript we see code like this:

```
var nate = {
  name: "Nate",
  guitars: ["Gibson", "Martin", "Taylor"],
  printGuitars: function() {
    var self = this;
    this.guitars.forEach(function(g) {
      // this.name is undefined so we have to use self.name
      console.log(self.name + " plays a " + g);
    });
  }
};
```

Because the fat arrow shares this with its surrounding code, we can instead write this:

```
var nate = {
  name: "Nate",
  guitars: ["Gibson", "Martin", "Taylor"],
  printGuitars: function() {
    this.guitars.forEach( (g) => {
      console.log(this.name + " plays a " + g);
    });
  }
};
```

Arrows are a great way to cleanup your inline functions. It makes it even easier to use higher-order functions in JavaScript.