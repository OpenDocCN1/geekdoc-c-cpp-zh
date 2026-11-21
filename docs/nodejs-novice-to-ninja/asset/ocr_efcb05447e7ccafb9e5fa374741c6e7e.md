```
});
```

The code calls the gameCreate() function in libshared/quizdb.js and passes the req.body object containing the form data. This inserts a new record into the database game table and returns its id—by calling the private dbInsert() function (shown above in the “Database Library” section):

```
// create a new game
export async function gameCreate(data) {
    const qCount = await questionCount();

    return await dbInsert({
        table: 'game',
        values: {
            question_offset : Math.floor( Math.random() * qCount ), // random start q
            questions_asked : clamp(1, data.questions_asked, 50),
            timeout_answered: clamp(5, data.timeout_answered, 60),
            score_correct   : clamp(-100, data.score_correct, 100),
            score_fastest   : clamp(-100, data.score_fastest, 100),
            score_incorrect : clamp(-100, data.score_incorrect, 100),
            score_noanswer  : clamp(-100, data.score_noanswer, 100)
        },
    });
    return: 'id'
});
}
```

Note the following:

+   • Each game record has a unique id integer which identifies the game.

The number can become long and is easy to guess. If you’re currently playing game 99, you could try joining game 100 or 101 and have a high success rate.

For this reason, game IDs are encrypted into a string using encode() and decode() in libshared/libid.js. This string also avoids using similar-looking characters such as zero and uppercase “o” or one and uppercase “I”.