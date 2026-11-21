Then add lib/string.js with the following code:

```
// string functions
// capitalize the first letter of all words
export function capitalize(str) {
  return str
    .trim()
    .toLowerCase()
    .split(' ')
    .map(word => word.charAt(0).toUpperCase() + word.slice(1))
    .join(' ');
}
```

Next, create a new routes subdirectory in your project folder for routing middleware. Add a new file at routes/hello.js with code to define the two routing functions:

```
// /hello/ route
import { Router } from 'express';
import { hello } from '../lib/locale.js';
import { capitalize } from '../lib/string.js';
export const helloRouter = Router();

// say hello in English
helloRouter.get('/:name', (req, res, next) => {
  res.render(
    'message',
    {
      title: `${hello.en} ${ capitalize( req.params.name )}!`
    }
  );
});

// say hello in a specific language
helloRouter.get('/:lang/:name', (req, res, next) => {
  res.render(
    'message',
    {
      title: `${ hello[req.params.lang] || hello.en } ${`
      capitalize( req.params.name )}!`
    }
  );
});
```