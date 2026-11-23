# # Implementing Multi-Turn RemoveFood

Users remove a food by saying “remove” and the name of a food. RemoveFood recognizes this by matching the “remove” command word and using the database to match the spoken food name. Because the user cannot undo removing a food, RemoveFood starts a VoiceAlertDialog so the user can confirm before deleting.

Listing 18-8 shows the RemoveFood implementation.

# LISTING 18-8: Matches remove command words and confirms before taking action

```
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
```
```