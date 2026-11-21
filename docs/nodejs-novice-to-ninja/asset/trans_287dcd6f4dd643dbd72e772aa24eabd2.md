

私有 dbUpdate() 方法类似，尽管它也接收一个带有名称/值对的 where 对象，以创建 SQL 字符串，例如：

```
UPDATE game SET time_started=$1 WHERE game_id=$2;
```

该函数确保名称和值正确解析：

```
// database UPDATE
// pass object: { table: <tablename>, values: <{ n1: v1,... }>,
// where: <{ n1: v1,... }> }
async function dbUpdate(upd) {
    const
        sym = [...Object.values( upd.values ), ...Object.values(
        upd.where )],
        vkey = Object.keys( upd.values ),
        val = vkey.map( (k, i) => `\$${ k }=$${ i + 1 }` ),
        ckey = Object.keys( upd.where ),
        cond = ckey.map( (k, i) => `\$${ k }=$${ i + val.length + 1 }`
    ),
    sql = `UPDATE ${ upd.table } SET ${ val.join() } WHERE ${ cond.join() }`;
    client = upd.client || await pool.connect();

    let updated = 0;

    try {
        // run update
        const u = await client.query(sql, sym);

        // successful?
        updated = u.rowCount;
    } catch(err) {
    } finally {
        if (!upd.client) client.release();
    }

    return updated;
}
```

记录删除 SQL 更简单。例如：

```
DELETE FROM game WHERE id=$1;
```

因此，dbDelete() 函数也是如此：

```
// database delete
// pass object: { table: <tablename>, where: <{ n1: v1,... }> }
// logical AND is used for all where name/value pairs
async function dbDelete(del) {
	const
	key = Object.keys( del.values ).map((v, i) => `$${ v }=$${ i + 1 }`),
	sql = `DELETE FROM ${ del.table } WHERE ${ key.join(' AND ' )}`;
	client = del.client || await pool.connect();

	let deleted = false;

	try {
		// run delete
		const d = await client.query(sql, Object.values( del.values ));
		deleted = d.rowCount;
	}
	catch(err) {
	}
	finally {
		if (!del.client) client.release();
	}

	return deleted;
}
```

最后，dbSelect() 是所有函数中最简单的，因为你必须指定自己的 SQL 字符串和参数数组：

```
// database SELECT
// pass SQL string and array of parameters
async function dbSelect(sql, arg = []) {
	const client = await pool.connect();
	try {
	const result = await client.query(sql, arg);
	return result && result.rows;
}
catch(err) {
console.log(err);
}
finally {
client.release();
}
}
```

原因是 SQL SELECT 查询可能多种多样且复杂。一些数据库库提供对象关系映射（ORM）方法来构建 SQL 查询字符串，但对于这个项目来说，这会有点大材小用！

## 问题数据库初始化

数据从 Open Trivia 数据库下载——这是一个免费使用的用户贡献问题和答案的仓库，带有 REST API。问题及其关联答案存储在问题和答案数据库表中。当用户首次访问测验主页时，可以由用户发起此操作。

## 应用程序启动时初始化数据？

应用程序可以在 Web 服务器启动时初始化问题。但是，可以启动任意数量的应用程序实例，每个实例都会尝试加载问题。将其设为用户请求可确保同一时间只有一台服务器加载问题。

.env 文件定义环境变量——包括数据库凭据和 QUIZ_QUESTIONS_MAX=500——以限制导入的问题数量。web/index.js 入口脚本加载模块并配置 Express 服务器：

```
// Express
import express from 'express';
import compression from 'compression';
```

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

默认情况下，主页 / 路由使用 libshared/quizdb.js 中的 questionCount() 函数获取数据库中的问题数量（参见 else 块）：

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

```
res.render('home', {
 title: cfg.title,
 questions: await questionCount(),
 questionsMax: cfg.questionsMax,
 imported: req.query?.imported || null
 });

 });
```

此计数和 questionsMax 会传递到 web/views/home.ejs 中的 HTML 视图。当可以加载更多问题时，它会显示一个带有 /?import 查询字符串的主页链接：

```
<% if (questions < questionsMax) { %>
<p><a href="/?import">Import questions&hellip;</a></p>
<% } %>
```

点击后，它会带有 ?import 查询字符串重新加载主页，这会触发上面的 if 块。这会执行 web/lib/questionsimport.js 中的 questionsImport() 并返回导入的问题数量。

然后代码会带有 ?imported=N 查询字符串重定向回主页，这会显示导入的问题数量。假设数据库中至少有一个问题，web/views/home.ejs 视图会显示 START 和 JOIN 游戏选项：

```
<% if (questions) { %>
<section class="tabs">
<article id="new">
<h2>START A NEW GAME</h2>
<!--- more code -->
<% } %>
```

## 导入问题的数量为何会有所不同？

Open Trivia 数据库 API 返回一组随机问题。有些可能是先前导入问题的重复，但数据库的 question.text 字段带有 UNIQUE 标志，以确保问题只能添加一次。

questionsImport() 函数有点长，因此请在编辑器中查看 web/lib/questionsimport.js。它使用一系列基于 Promise 的函数，通过 Promise.allSettled() 对 https://opentdb.com/api.php 的 Open Trivia API 进行最多十次并发调用。数据使用 node-fetch 模块获取。

## 原生 Node.js Fetch()

Deno 有用地实现了浏览器 Fetch API，因此你可以在服务器应用程序中使用它。类似的 Fetch API 在 Node.js 18 版本中到来，但它是实验性的。这里使用第三方模块以实现向后兼容性。

Open Trivia API 返回如下 JSON 数据：

```
{
  "response_code": 0,
  "results": [
    {
      "category": "History",
      "type": "multiple",
      "difficulty": "medium",
      "question": "The crown of the Empire State Building was
originally built
for what purpose?",
      "correct_answer": "Airship Dock",
      "incorrect_answers": [
        "Lightning Rod",
        "Antennae",
        "Flag Pole"
      ]
    },
    {
      "category": "Entertainment: Cartoon & Animations",
      "type": "multiple",
      "difficulty": "easy",
      "question": "Which of these is NOT a Disney cartoon character?",
      "correct_answer": "Daffy Duck",
      "incorrect_answers": [
        "Donald Duck",
        "Daisy Duck",
        "Scrooge McDuck"
      ]
    },
    {
      "category": "History",
      "type": "multiple",
      "difficulty": "hard",
      "question": "What was the original name of New York City?",
      "correct_answer": "New Amsterdam",
      "incorrect_answers": [
        "New London",
        "New Paris",
        "New Rome"
      ]
    }
  ]
}
```

这些数据被转换为 JavaScript 值，进行格式化，并且每个问题/答案集通过调用 libshared/quizdb.js 中的 questionAdd(question, answer) 函数添加到数据库中。每个问题和答案集都在数据库事务中插入，因此如果任何 SQL INSERT 操作失败，它们都会失败：

```
// add a new question and answer set
export async function questionAdd(question, answer) {
const client = await pool.connect();
let commit = false;

try {
// new transaction
await client.query('BEGIN');

// add question
const qId = await dbInsert({
client,
table: 'question',
values: {
text: question
},
return: 'id'
})
```

