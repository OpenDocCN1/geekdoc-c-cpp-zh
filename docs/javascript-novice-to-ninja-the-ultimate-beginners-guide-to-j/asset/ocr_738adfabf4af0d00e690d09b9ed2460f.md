This method of adding custom properties is certainly more long-winded than using a constructor function, where the initial values are passed as an argument to the constructor function. This can be fixed by adding an init() method to the Superhuman object that accepts initialization properties:

```
Superhuman.init = function(name,realName){
this.name = name;
this.realName = realName;
this.init = undefined; // this line removes the init
// function, so it can only be called once
return this;
}
```

Now a new object can easily be created and initialized:

```
const batman = Object.create(Superhuman);
batman.init('Batman','Bruce Wayne');
batman.change();
<< 'Bruce Wayne goes into a phone box and comes out as
>> Batman!'
```

A new object can also be created and initialized in a single line by adding the call to the init() method at the end of the line that creates the object. This is an example of chaining (a technique that will be explained in more detail later in the chapter):

```
const aquaman = Object.create(Superhuman).init('Aquaman',
<< 'Arthur Curry');
aquaman.change();
<< 'Arthur Curry goes into a phone box and comes out
>> as Aquaman!'
```