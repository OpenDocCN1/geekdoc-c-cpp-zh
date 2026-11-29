
```
Helloworld.cpp:6:11: warning: missing terminating '"' character
[-Winvalid-pp-token]
cout << "Hello World\n;
Helloworld.cpp:6:11: error: expected expression
Helloworld.cpp:10:2: error: expected '}'
}
Helloworld.cpp:5:1: note: to match this '{'
{
1 warning and 2 errors generated.
```

**NOTE:** When you are writing programs it is ALWAYS a good idea when writing paired punctuation symbols like the left and right parenthesis to write both characters of the pair of symbols. This can be a bit tricky as you may not know what you are going to place inside the pair of symbols. The point is that by beginning with the pair of symbols, you will never forget one of the pair. To take care of the problem of not knowing what may go into the symbols, simply leave some space between them when you write them so you have room for what will be written in them.

**Examples:**
```
(
)
[
]
{
}
```

| Symbol | Description |
| :--- | :--- |
| `'` | The single apostrophe also always comes in pairs to denote the beginning of a special sequence and the end of a special sequence. This single apostrophe pair typically contains a single character except when the character is an 'escaped' character in which case the pair can contain two characters, the first of which is a backslash, and the second of which is a character. When, for example, wanting to display a quotation mark as a quotation character, it must be preceded by a backslash character, followed by the character '', followed by the closing single apostrophe. |
| `:` | The colon is used as a special purpose punctuation character. It appears in certain sentences to separate certain words from one another. Its use is specific to its purpose therefore we will be describing the colon in the context in which it is used. |

As we describe the C++ language, we will be describing when and how these punctuation characters are used in your sentences. For the time being you should be aware that there are certain characters (defined in the table above) used for punctuation.

## On to the Vocabulary of C++

![](img/e9fd533c0546735e7c902de7b7a8f521_19_0.png)

### A C++ World Cloud?

Now that we've covered the punctuation characters we can begin to cover the vocabulary. Just as in any spoken language the vocabulary of C++ consists of words that have specific meanings. When first seeing a word it is often difficult to understand the word and how it is used in context. Said differently, how can the word be combined with other words in order to make sense in sentences you write in the language. The reason that we have chosen to break the language up in the way that we have is that this is the very way that we learn words when we learn a language. We are first exposed to the word and given its meaning and then we are shown how the word is used in a sentence. In a programming language the sentences that are made from words are very specific. You cannot deviate from the sentence in which the words are used. In a programming language this defines specific sentence types. Just as punctuation is used in very special ways and the rules of punctuation cannot be violated, the same can be said of words in the C++ language. The rules that govern how words are used are very specific and deviation from these rules will result in compiler errors. So if you don't wish to receive compiler errors, pay attention to the rules for using words of the C++ vocabulary.

For a moment, let's consider the English language. There are times when a sentence can begin with a noun or a pronoun. It would be fine to write sentences like,

> "Jerry went to the park."
> "The automobile drove to the mall."

whereas it would not be okay to construct a sentence like,

> "rat chased the dog."

The sentence doesn't sound right and usually when this is the case we could assume that there is something wrong with the sentence. The same is true for words in a programming language. Incorrect use of words will make the sentence "sound wrong" in C++ sentences. When you first learn to program in C++ any C++ sentence that you write may seem like gibberish. As you begin to learn and write C++ sentences you will get used to recognizing when C++ sentences sound wrong.

In C++ the words that can be used in sentences are generally called keywords. There are quite a few keywords and of course they all have different purposes when used in C++ sentences. When you learn a language for the very first time, the sentences that you are taught are very simple ones. Naturally, these very simple sentences use a limited number of words that you will learn. Consider if you will that the words we will identify are for the simpler sentences that will follow. Later, as you progress in your learning of the C++ language the sentences will become more complex and necessarily use more of the vocabulary that can be used in the language. The set of words that will be identified are those that will be used in the simpler sentences of C++. Keep in mind that the complete set of keywords is larger than what will be presented here.

> A compiler error is caused when a vocabulary word is spelled incorrectly, or it is used incorrectly. A sentence is incorrectly formed or when a paragraph is improperly specified.
> * In English, when we write an incorrect sentence it is usually marked with an asterisk.

## Beginning Vocabulary in the C++ Programming Language

| Word | Brief Explanation/Description |
|---|---|
| break | used to change the behavior of a loop |
| case | used to specify an option in a switch statement |
| continue | used to change the behavior of a loop |
| default | the very last thing to do in a switch statement |
| do | signifies the start of a loop |
| else | the other part of an if statement |
| for | signifies the start of a counting loop |
| if | signifies the beginning of a conditional statement |
| import | specifies a library header file should be included |
| namespace | specifies the list of symbols to be recognized by the compiler |
| return | specifies that a function is finished its work |
| switch | Begins a multi-condition conditional statement |
| using | used in conjunction with the word namespace as in using a namespace |
| while | signifies the start of a loop |

**Comment:** These words are to be written EXACTLY as shown. In other words, as lower case words. Writing them with any upper case character will cause the compiler to misunderstand the word and display an error.

**Side Note:** Everything written for a computer to understand can be one of two types of things – either program instructions or data – that is all. The program instructions that process a program (a kind of data) is called a compiler. The compiler translates the program instructions you write into instructions the computer understands.

This set of words is a basic set of words that can be used to start a sentence in the C++ language. There are some other sentential elements (parts of a sentence in C++) that can also be used to start a sentence in the C++ language and they will be described later. For now let's assume this is the basic set of words you are to use to begin sentences in the C++ language.

Some of these words make up a complete sentence. For example:

```
break;
continue;
return;
```

These are examples of complete sentences in the C++ language. If you were to write these, you would be writing a correct sentence in the C++ language. Other words require additional language parts (sentential elements) to create complete sentences. The following words are those that require these additional sentential elements as indicated by the ellipsis (...).

```
do ... ;
else ...;
for ...;
if ...;
if ... ; else ...;
import ...;
using namespace ...;
return ...;
switch ... ; case ... default;
while ...;
```

These words constitute a basic set of words in the C++ language. If you want to write a sentence in the C++ language you can safely use one of these words as a starting word of the sentence. Of course some of those words will only constitute complete correct sentences when additional parts of the language are added. If a sentence begins otherwise (with some other word, unless described), the compiler will produce an error.

Consider these words the beginning of your C++ vocabulary. You could walk around saying words like break, continue, return and your sentence fragments would be correct.

As sentences in English contain other kinds of words, which do not usually appear at the beginning of a sentence, so too does C++ have words that function in this capacity. Some, like the words that can begin sentences, are in fact single words, while others are more complex constructions based on more primitive parts of the C++ language. Think about the propositional phrase of a sentence. A prepositional phrase begins with a preposition. A preposition is a word like,
