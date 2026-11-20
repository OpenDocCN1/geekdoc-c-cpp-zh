Here is a basic example of storing information. To save a value locally, use:

```
localStorage.setItem('name', 'Walter White');
```

To illustrate that it's being saved locally, try completely closing your browser, reopening it, and entering the following code in the console:

```
localStorage.getItem('name');
<< "Walter White"
```

Rather than using the getItem() and setItem() methods, assignment can be used instead. In the next example, we simply reference localStorage.name as if it was a variable to change its value:

```
localStorage.name = 'Heisenberg';
console.log(localStorage.name);
<< "Heisenberg";
```

To remove an entry from local storage, use the removeItem method:

```
localStorage.removeItem('name');
```

Alternatively, this can be done using the delete operator:

```
delete localStorage.name;
```

To completely remove everything stored in local storage, use the clear() method: