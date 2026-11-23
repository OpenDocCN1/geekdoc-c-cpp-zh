
## Implementing Multi-Turn RemoveFood

Users remove a food by saying “remove” and the name of a food. RemoveFood recognizes this by matching the “remove” command word and using the database to match the spoken food name. Because the user cannot undo removing a food, RemoveFood starts a VoiceAlertDialog so the user can confirm before deleting.

Listing 18-8 shows the RemoveFood implementation.

### Listing 18-8: Matches remove command words and confirms before taking action

```java
public class RemoveFood implements VoiceActionCommand
{
   private static final String TAG = "RemoveFood";
   private WordMatcher match;
   private Context context;
   private VoiceActionExecutor executor;
   private FtsIndexedFoodDatabase foodFts;
   private boolean relaxed;
   public RemoveFood(Context context, VoiceActionExecutor executor,
         FtsIndexedFoodDatabase foodFts, boolean relaxed)
   {
      String[] commandWords =
         context.getResources().getStringArray(
         R.array.food_remove_command);
      if (relaxed)
      {
         // match "remove" if 3 of the 4 soundex characters match
         match = new SoundsLikeThresholdWordMatcher(3, commandWords);
      }
      else
      {
         //exact match
         match = new WordMatcher(commandWords);
      }
      this.context = context;
      this.executor = executor;
      this.foodFts = foodFts;
      this.relaxed = relaxed;
   }
   public boolean interpret(WordList heard, float[] confidence)
   {
      Food toRemove = null;
      //match "remove"
      int matchIndex = match.isInAt(heard.getWords());
      //match the food to remove
      if (matchIndex > 0)
      {
         String freeText = heard.getStringAfter(matchIndex);
         List<MatchedFood> match;
         if (relaxed)
             // for relaxed add prefix matching
             match = foodFts.retrieveBestMatch(freeText, true, true, false);
         else
             match = foodFts.retrieveBestMatch(freeText, false, true, false);
         if (match.size() > 0)
             toRemove = match.get(0).getFood();
      }

      //start another VoiceAction
      //to confirm before removing
      if (toRemove != null) {
          final Food foodToRemove = toRemove;
          final VoiceAlertDialog confirmDialog = new VoiceAlertDialog();
          // add listener for positive response
          // use relaxed matching to increase chance of understanding user
          confirmDialog.addRelaxedPositive(new OnUnderstoodListener() {
              @Override
              public void understood() {
                  Log.d(TAG, "REMOVE!: " + foodToRemove);
                  FtsIndexedFoodDatabase.getInstance(context).removeFood(
                      foodToRemove.getName());
                  String toSayRemoved =
                      String.format(
                          context.getResources().getString(
                              R.string.food_remove_complete),
                          foodToRemove.getName()));
                  executor.speak(toSayRemoved);
              }
          });

          //prompt for the confirm VoiceAction
          String toSay = String.format(
              context.getResources().getString(
                  R.string.food_remove_confirm_prompt),
              foodToRemove.getName());
          confirmDialog.setPrompt(toSay);
          confirmDialog.setSpokenPrompt(toSay);

          // if the user says anything else besides the yes words cancel
          confirmDialog.setNotUnderstood(new OnNotUnderstoodListener() {
              @Override
              public void notUnderstood(List<String> heard, int reason) {
                  String toSayCancelled = context.getResources().getString(
                      R.string.voiceaction_cancelled_response);
                  executor.speak(toSayCancelled);
              }
          });
          executor.execute(confirmDialog);
      }
      return (toRemove != null);
   }
}
```

> Use Android resources to define all prompts and command words. Also, use the String.format syntax to construct any prompts. By doing so you can utilize Android's resources mechanism to support multiple languages, even if they have different grammatical structure.

AddFood and RemoveFood are two VoiceActionCommands that implement the Food Edit voice action. When successfully used, the commands allow the user to manipulate the food database. However, this chapter has not yet described what the app can do to help the user succeed. The next two sections show how to reduce the chances of failure and how to respond if failure occurs so that it does not occur repeatedly.

## Making a Best Guess

If an app cannot match what the user said exactly, perhaps it could make a best guess. When the guess is correct, the app will appear to work as normal. When incorrect, the user will have to wait as the app incorrectly responds. As long as the app guesses correct more times than not and incorrect responses don't annoy the user too much, continuing to make a best guess is a good idea. An app can make a best guess by relaxing match strictness or by using domain knowledge to make an educated guess.

### Relaxing Match Strictness

To highlight how relaxing match strictness works consider the FoodLookup VoiceActionCommand. FoodLookup is an example of a VoiceActionCommand that is likely to have trouble understanding what the user said. It needs to match dynamic command words, which consist of any foods in the food database. There could be a large number of foods in the database and some could be hard to understand. Therefore, FoodLookup must do extra work to find a match. If it relies on matching that is too strict, the user will have to retry often due to FoodLookup not understanding.

To improve the chances of a match, FoodLookup performs multiple database searches, each with more relaxed search criteria. The more relaxed the criteria, the more the correct result relies on the database's ranking mechanism. Additionally, the database indexes use FTS's stemmer for all food names. Chapter 17 describes using the FTS database and stemmers. Both these strategies allow FoodLookup to make a best guess and increase the number of times that it understands the user. Listing 18-9 shows the code.

### Listing 18-9: Searches for a match with relaxed criteria if necessary

```java
public class FoodLookup implements VoiceActionCommand
{
    private static final String TAG = "FoodLookup";
    private VoiceActionExecutor executor;
    private FtsIndexedFoodDatabase foodFts;
    private Context context;

    public FoodLookup(Context context, VoiceActionExecutor executor,
                      FtsIndexedFoodDatabase foodFts)
    {
        this.context = context;
        this.executor = executor;
        this.foodFts = foodFts;
    }

    public boolean interpret(WordList heard, float[] confidence)
    {
        boolean success = false;
        boolean or = false;
        boolean prefix = false;
        boolean phrase = true;
        String said = heard.getSource();
        List<MatchedFood> foods =
                foodFts.retrieveBestMatch(said, prefix, or, phrase);

        // phrase query
        if (foods.size() == 0)
        {
            or = false;
            prefix = false;
            phrase = true;
            foods = foodFts.retrieveBestMatch(said, prefix, or, phrase);
        }

        // word query
        if (foods.size() == 0)
        {
            or = false;
            prefix = false;
            phrase = false;
            foods = foodFts.retrieveBestMatch(said, prefix, or, phrase);
        }

        // word or query
        if (foods.size() == 0)
        {
            or = true;
            prefix = false;
            phrase = false;
            foods = foodFts.retrieveBestMatch(said, prefix, or, phrase);
        }

        // word, prefix, or query
        if (foods.size() == 0)
        {
            or = true;
            prefix = true;
            phrase = false;
            foods = foodFts.retrieveBestMatch(said, prefix, or, phrase);
        }

        if (foods.size() > 0)
        {
            Food heardFood = foods.get(0).getFood();
            String resultFormat =
            context.getResources().getString(
            R.string.food_lookup_result);
            String toSay =
            String.format(resultFormat, heardFood.getName(),
            heardFood.getFormattedCalories());
            Log.d(TAG, "heard a food " + heardFood);
            success = true;
            executor.speak(toSay);
        }
        return success;
    }
}
```

FoodLookup performs a series of queries in the following order:

- 1. Phrase query: Matches the entire recognition phrase with the foods in the database.
- 2. Word query: Relaxes the phrase requirement, but all words must still match.
- 3. Word or query: Turns the query from an AND to an OR query.
- 4. Word, prefix, or query: Adds prefix matching.

Beyond these relaxations, the code could use the same queries on phonetic forms of the words. This would require creating and populating a new database field or using Lucene's indexing mechanism.

The result of these multiple database searches is a VoiceActionCommand that makes a best guess at what the user says using functions available from the database.

### Relaxing Strictness Between Commands

FoodLookup shows an example of a single command that relaxes its search criteria. When an app has a VoiceAction with multiple commands, you may prefer that it try all possible commands with strict criteria and then try again with more relaxed criteria only if necessary. That way, each command has an equal chance to match before resorting to relaxed matching. To implement this, your
