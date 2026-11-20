We'll also need a file called main.js that is saved in the same folder as the hero.html file. In this file, let's start off by assigning the form to a variable and then adding an event listener for when the form is submitted:

```
const form = document.forms['hero'];
form.addEventListener('submit', makeHero, false);
```

The event listener will invoke the makeHero() function when the form is submitted. This function will return an object based on the information provided in the form. Let's implement that function by adding this code to main.js:

```
function makeHero(event) {
  event.preventDefault(); // prevent the form from being
  ↳ submitted
  const hero = {}; // create an empty object
  hero.name = form.heroName.value; // create a name property
  ↳ based on the input field's value
  alert(JSON.stringify(hero)); // convert object to JSON
  ↳ string and display in alert dialog
  return hero;
}
```

This function uses the event.preventDefault() method to stop the form from being submitted. We then create a local variable called hero and assign it to an empty object literal. We'll then augment this object with properties from the form, although we only have the name property at the moment.

Once the hero object is created, it would probably be returned by the function then used elsewhere in the rest of the program. Since this is just for demonstration purposes, we simple use the JSON.stringify() method to convert the hero object into a JSON string and display it in an alert dialog.