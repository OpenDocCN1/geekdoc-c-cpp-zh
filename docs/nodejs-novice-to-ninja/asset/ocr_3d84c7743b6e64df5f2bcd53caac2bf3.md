```
// modules
import { questionCount, gameCreate, gameFetch } from
'./libshared/quizdb.js';
import { questionsImport } from './lib/questionsimport.js';
import * as libId from './libshared/libid.js';

// configuration
const cfg = {
  dev: ((process.env.NODE_ENV).trim().toLowerCase() !==
  'production'),
  port: process.env.NODE_PORT || 8000,
  domain: process.env.QUIZ_WEB_DOMAIN,
  wsDomain: process.env.QUIZ_WS_DOMAIN,
  title: process.env.QUIZ_TITLE,
  questionsMax: parseInt(process.env.QUIZ_QUESTIONS_MAX, 10)
};

// Express initiation
const app = express();

// use EJS templates
app.set('view engine', 'ejs');
app.set('views', 'views');

// GZIP
app.use(compression());

// body parsing
app.use(express.urlencoded({ extended: true }));
```

By default, the home page / route fetches the number of questions in the database using the questionCount() function in libshared/quizdb.js (see the else block):

```
// home page
app.get('/', async (req, res) => {
  if (typeof req.query.import !== 'undefined') {
    // import new questions and redirect back
    res.redirect(`/?imported=${ await questionsImport() }`);
  }
  else {
    // home page template
```