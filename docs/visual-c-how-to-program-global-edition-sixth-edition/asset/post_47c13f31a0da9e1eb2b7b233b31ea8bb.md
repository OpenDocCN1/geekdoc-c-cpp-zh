
- f) It's always better to use strings, rather than StringBuilder, because strings containing the same value will reference the same object.
- g) string method toUpper creates a new string with the first letter capitalized.

## 16.2 Fill in the blanks in each of the following statements:

- a) To concatenate strings, use operator ______, StringBuilder method ______ or string method ______.
- b) StringBuilder method ______ first formats the specified string, then concatenates it to the end of the StringBuilder.
- c) If the arguments to a Substring method call are out of range, a(n) ______ exception is thrown.
- d) A C in a format string means to output the number as ______.

## Answers to Self-Review Exercises

16.1 a) True. b) False. strings are immutable; they cannot be modified after they’re created. StringBuilder objects can be modified after they’re created. c) False. EnsureCapacity simply ensures that the current capacity is at least the value specified in the method call. d) True. e) True. f) False. StringBuilder should be used if the string is to be modified. g) False. string method toLower creates a new string with all of its letters capitalized.

16.2 a) +, Append, Concat. b) AppendFormat c) ArgumentOutOfRangeException. d) currency.

## Exercises

### 16.3 (Displaying substrings)
Write an app that uses string method Substring to display all possible substrings inside a string input by the user inside a ListBox. Also make a Clear button to reset all the fields.

### 16.4 (Random Sentences and Story Writer)
Write an app that uses random-number generation to create sentences. Use four arrays of strings called article, noun, verb and preposition. Create a sentence by selecting a word at random from each array in the following order: article, noun, verb, preposition, article, noun. As each word is picked, concatenate it to the previous words in the sentence. The words should be separated by spaces. When the sentence is output, it should start with a capital letter and end with a period. The program should generate 10 sentences and output them to a text box.
The articles should be filled as follows: The articles "the", "a", "one", "some" and "any"; the noun array should contain the nouns "boy", "girl", "dog", "town" and "car"; the verb array should contain the past-tense verbs "drove", "jumped", "ran", "walked" and "skipped"; and the preposition array should contain the prepositions "to", "from", "over", "under" and "on".

### 16.5 (Pig Latin)
Write an app that encodes English-language phrases into pig Latin. Pig Latin is a form of coded language often used for amusement. Many variations exist in the methods used to form pig Latin phrases. For simplicity, use the following algorithm:
To translate each English word into a pig Latin word, place the first letter of the English word at the end of the word and add the letters "ay." Thus, the word "jump" becomes "umpjay," the word "the" becomes "hetay" and the word "computer" becomes "omputercay." Blanks between words remain blank. Assume the following: The English phrase consists of words separated by blanks, there are no punctuation marks and all words have two or more letters. Enable the user to input a sentence. Use techniques discussed in this chapter to divide the sentence into separate words. Method GetPigLatin should translate a single word into pig Latin. Keep a running display of all the converted sentences in a text box.

### 16.6 (All Possible Three-Letter Words from a Five-Letter Word)
Write a program that reads a five-letter word from the user and produces all possible three-letter combinations that can be derived from the letters of the five-letter word. For example, the three-letter words produced from the word “bathe” include the commonly used words “ate,” “bat,” “bet,” “tab,” “hat,” “the” and “tea,” and the 3-letter combinations “bth,” “eab,” etc.

### 16.7 (Counting Vowels and Consonants)
Write a program that counts the number of vowels, consonants and special characters from a given string. Have it do this for an arbitrary string input by the user.

## Making-a-Difference Exercises

### 16.8 (Project: Cooking with Healthier Ingredients)
Obesity in the United States is increasing at an alarming rate. Check the map from the Centers for Disease Control and Prevention (CDC) at http://stateofobesity.org/adult-obesity/, which shows obesity trends in the United States over the last 20 years. As obesity increases, so do occurrences of related problems (e.g., heart disease, high blood pressure, high cholesterol, type 2 diabetes). Write a program that helps users choose healthier ingredients when cooking, and helps those allergic to certain foods (e.g., nuts, gluten) find substitutes. The program should read a recipe from the user and suggest healthier replacements for some of the ingredients. For simplicity, your program should assume the recipe has no abbreviations for measures such as teaspoons, cups, and tablespoons, and uses numerical digits for quantities (e.g., 1 egg, 2 cups) rather than spelling them out (one egg, two cups). Some common substitutions are shown in Fig. 16.16. Your program should display a warning such as “Always consult your physician before making significant changes to your diet.”

| Ingredient | Substitution |
| :--- | :--- |
| 1 cup sour cream | 1 cup yogurt |
| 1 cup milk | 1/2 cup evaporated milk and 1/2 cup water |
| 1 teaspoon lemon juice | 1/2 teaspoon vinegar |
| 1 cup sugar | 1/2 cup honey, 1 cup molasses or 1/4 cup agave nectar |
| 1 cup butter | 1 cup margarine or yogurt |
| 1 cup flour | 1 cup rye or rice flour |
| 1 cup mayonnaise | 1 cup cottage cheese or 1/8 cup mayonnaise and 7/8 cup yogurt |
| 1 egg | 2 tablespoons cornstarch, arrowroot flour or potato starch or 2 egg whites or 1/2 of a large banana (mashed) |
| 1 cup milk | 1 cup soy milk |
| 1/4 cup oil | 1/4 cup applesauce |
| white bread | whole-grain bread |

Fig. 16.16 Common ingredient substitutions.

Your program should take into consideration that replacements are not always one-for-one. For example, if a cake recipe calls for three eggs, it might reasonably use six egg whites instead. Conversion data for measurements and substitutes can be obtained at websites such as
http://chinesefood.about.com/od/recipeconversionfaqs/f/usmetricrecipes.htm
http://www.pioneerthinking.com/eggsub.html
http://www.gourmetsleuth.com/conversions.htm

Your program should consider the user's health concerns, such as high cholesterol, high blood pressure, weight loss, gluten allergy, and so on. For high cholesterol, the program should suggest substitutes for eggs and dairy products; if the user wishes to lose weight, low-calorie substitutes for ingredients such as sugar should be suggested.

### 16.9 (Project: Spam Scanner)
Spam (or junk e-mail) costs U.S. organizations billions of dollars a year in spam-prevention software, equipment, network resources, bandwidth, and lost productivity. Research online some of the most common spam e-mail messages and words, and check your own junk e-mail folder. Create a list of 30 words and phrases commonly found in spam messages. Write an app in which the user enters an e-mail message. Then, scan the message for each of the 30 keywords or phrases. For each occurrence of one of these within the message, add a point to the message's "spam score." Next, rate the likelihood that the message is spam, based on the number of points it received.

### 16.10 (Project: SMS Language)
Short Message Service (SMS) is a communications service that allows sending text messages of 160 or fewer characters between mobile phones. With the proliferation of mobile phone use worldwide, SMS is being used in many developing nations for political purposes (e.g., voting opinions and opposition), reporting news about natural disasters, and so on. For example, check out comunicia.org/radio2.0/archives/87. Since the length of SMS messages is limited, SMS Language—abbreviations of common words and phrases in mobile text messages, e-mails, instant messages, etc.—is often used. For example, "in my opinion" is "IMO" in SMS Language. Research SMS Language online. Write a program in which the user can enter a message using SMS Language, then the program translates it into English (or your own language). Also provide a mechanism to translate text written in English (or your own language) into SMS Language. One potential problem is that one SMS abbreviation could expand into a variety of phrases. For example, IMO (as used above) could also stand for "International Maritime Organization," "in memory of," etc.
