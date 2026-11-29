
- 1. Changing the spelling of any block scope identifiers, and references to them, to some other spelling. (This will be necessary if the new, file scope identifier has identical spelling and access to it is required from within the scope in which the local identifier is visible.) There is also the potential cost associated with the block scope identifier not having the ideal attributes, plus the cost of developer relearning associated with the change of an existing identifier spelling.

- 2. Selecting another spelling for the file scope identifier. To know that a selected spelling clashes with another identifier requires that the creator of the new identifier have access to all of the source that #include the header containing its declaration. There is also the potential cost associated with the file scope identifier not having the ideal attributes. There is no relearning cost because it is a new identifier.

- 3. Accepting the potential cost of deviating from the guideline recommendation dealing with identifier spellings.

Each of these options has different potential benefits; they are, respectively:

- 1. The benefits of following the identifier spelling guideline recommendations are discussed elsewhere. The benefit is deferred.

- 2. No changes to existing source need to be made, and it is not necessary for developers declaring new file scope identifiers to have access to all of the source that #include the header containing its declaration. The benefit is deferred.

- 3. There is no benefit or immediate cost. There may be a cost to pay later for the guideline deviation.

## Block scope

Because of their temporary nature and their limited visibility some coding guideline documents recommend the use of short identifiers (measured in number of characters) for block scope object definitions. What is the rationale for this common recommendation?

Some developers openly admit to using short identifiers because they are quicker to type. As pointed out elsewhere, the time taken by a developer to type the characters of an identifier is not significant, compared to the costs to subsequent readers of the source code of a poorly chosen name. Your author suspects that it is the cognitive effort required to create a meaningful name that many developers are really trying to avoid.

What are the properties of identifiers, in block scope, that might be a consideration in the choice of their names?

- They are likely to appear more frequently within the block that defines them than names having file scope (see Figure 1821.5).
- The semantic concepts they denote are likely to occur in other function definitions.
- A program is likely to contain a large number of different block scopes.
- Their length is likely to have greater impact on the layout of the source code than other identifiers.
- Translators do not enforce any uniqueness requirements for names appearing in different block scopes.
- They need to be memorable only while reading the function definition that contains them. Any memories remaining after that block has been read should not cause confusion with names in other function definitions.

### 2.2.4 Suggestions for spelling usage

The following list provide suggestions on how to make the best use of available resources (a reader’s mental capabilities) when creating identifier spellings. The studies on which these suggestions are based have mostly used English speakers as subjects. The extent to which they are applicable to developers or readers of non-English languages is not known (other suggestions may also be applicable for other languages).

These suggestions are underpinned by the characteristics of both the written and spoken forms of English and the characteristics of the device used to process character sequences (the human brain). There is likely to be a great deal of interdependence between these two factors. The characteristics of English will have been shaped by the characteristics of the device used to create and process it.

- Delimiting subcomponents. Written English separates words with white space. When an identifier spelling is composed of several distinct subcomponents, and it is considered worthwhile to provide a visual aid highlighting them, use of an underscore character between the subcomponents is the closest available approximation to a reader’s experience with prose. Some developers capitalize the first letter of each subcomponent. Such usage creates character sequences whose visual appearance are unlike those that readers have been trained on. For this reason additional effort will be needed to process them.

In some cases the use of one or more additional characters may increase the effort needed to comprehend constructs containing the identifier (perhaps because of line breaks needed to organize the visible source). Like all identifier spelling decisions a cost/benefit analysis needs to be carried out.

- Initial letters. The start of English words are more significant than the other parts for a number of reasons. The mental lexicon appears to store words by their beginnings and spoken English appears to be optimized for recognizing words from their beginnings. This suggests that it is better to have differences in identifier spelling at the beginning (e.g., cat, bat, mat, and rat) than at the end (e.g., cat, cab, can, and cad).

- Pronounceability. Pronounceability may appear to be an odd choice for a language that is primarily read, not spoken. However, pronounceability is an easy-to-apply method of gauging the extent to which a spelling matches the characteristics of character sequences found in a developers native language. Given a choice, character sequences that are easy to pronounce are preferred to those that are difficult to pronounce.

- Chunking. People find it easier to remember a sequence of short (three or four letters or digits) character sequences than one long character sequence. If a non-wordlike character sequence has to be used, breaking the character sequence into smaller chunks by inserting an underscore character between them may be of benefit to readers.

- Semantic associations. The benefits of identifier spellings that evoke semantic associations, for readers are pointed out in these and other coding guideline documents. However, reliably evoking the desired semantic associations in different readers is very difficult to achieve. Given a choice, an identifier spelling that evokes, in many people, semantic associations related to what the identifier denotes shall be preferred to spellings that evoke them in fewer people or commonly evokes semantic associations unrelated to what the identifier denotes.

- Word frequency. High-frequency words are processed more rapidly and accurately than low-frequency words. Given a choice, higher-frequency words are preferred to lower-frequency words.

#### 2.2.4.1 Existing conventions

In many cases developers are adding identifiers to an existing code base that already contains thousands, if not tens of thousands, of identifiers. The maintainers of this existing code will have learned the conventions used (if only implicitly). Having new identifier spellings follow existing conventions enables maintainers to continue to obtain the benefits from what they have learned, and does not increase costs by requiring that exceptions be handled or new conventions learned. Following an existing convention has a benefit in its own right, independently of the original reasons (which may not even have been valid at the time) for adopting it.

One problem with existing source code conventions is finding out what they are. It is possible that the conventions used will vary across the files making up a program (perhaps following the habits and characteristics of the original authors). The following discussion attempts to highlight the main convention domains that affect identifier spellings:

- Natural language usage conventions. For instance, word order and creating new words by joining together—compounding—existing words. There are often rules for ordering and compounding words and speakers of languages often are sensitive to these rules (usually implicitly following them without consciously being aware of it or even explicit having knowledge of what the rules are).
- General software development conventions. For instance, using the abbreviation ptr to denote something related to pointers.
- C language developer conventions. For instance, using uppercase letters for identifier spellings denoting macro definitions or typedef names.
- Development group conventions. It is your author's experience that these are rarely effectively enforced and noncompliance is common (even among developers attempting to follow them).926 Without measurements confirming that any development group guidelines are followed in the source being maintained, it is suggested that these conventions be ignored from the point of view of achieving a benefit by considering them when creating new identifier spellings. However, claiming to follow them may reduce the effort of dealing with management, a topic that is outside the scope of this book.
- Host environment conventions. Developers who primarily work within a particular host environment (e.g., Linux or Microsoft Windows) often follow conventions specific to that environment. Whether this is because of the influence of a particular vendor or simply the drifting apart of two communities, is not known.
- An individual's experience. For all the supposed dynamism of the software business, developers can be remarkably conservative in their identifier-naming habits, often being very resistant to change.

Table 925: Occurrence of identifier declarations in various scopes and name spaces (as a percentage of all identifiers within the scope/name space in the visible form of the .c files; unique identifiers are in parentheses (containing particular character sequences (the phrase spelled using upper-case letters is usually taken to mean that no lower-case letters are used, i.e., digits and underscore are included in the possible set of characters, for simplicity and accuracy the set of characters omitted are listed).

| | no lower-case | no upper-case | no underscore | no digits | only first character upper-case |
|---|---|---|---|---|---|
| file scope objects | 0.8 ( 1.0) | 80.3 ( 79.1) | 29.6 ( 25.4) | 87.3 ( 85.7) | 5.2 ( 5.7) |
| block scope objects | 1.3 ( 1.8) | 91.9 ( 81.3) | 79.9 ( 58.9) | 96.3 ( 93.0) | 1.3 ( 3.1) |
| function parameters | 0.1 ( 0.1) | 94.2 ( 88.9) | 86.1 ( 57.4) | 86.2 ( 84.4) | 0.4 ( 0.9) |
| function definitions | 0.2 ( 0.2) | 59.0 ( 52.1) | 27.6 ( 24.1) | 87.1 ( 86.4) | 29.9 ( 27.3) |
| struct/union members | 0.5 ( 0.8) | 78.5 ( 71.8) | 65.7 ( 51.3) | 93.2 ( 91.4) | 12.0 ( 14.2) |
| function declarations | 0.7 ( 0.5) | 55.5 ( 57.1) | 27.3 ( 26.5) | 88.7 ( 87.5) | 32.4 ( 30.1) |
| tag names | 5.7 ( 6.6) | 60.7 ( 63.8) | 25.6 ( 21.6) | 88.1 ( 85.9) | 18.4 ( 14.5) |
| typedef names | 14.0 ( 17.0) | 37.0 ( 33.5) | 45.0 ( 40.4) | 89.7 ( 89.3) | 39.8 ( 37.4) |
| enumeration constants | 50.0 ( 50.0) | 10.0 ( 10.0) | 70.0 ( 70.0) | 70.0 ( 70.0) | 30.0 ( 30.0) |
| function definitions | 27.2 ( 48.1) | 89.4 ( 91.4) | 10.0 ( 10.0) | 79.4 ( 79.4) | 11.1 ( 11.1) |
| macro definitions | 78.4 ( 79.9) | 4.9 ( 5.0) | 15.5 ( 13.0) | 70.9 ( 69.3) | 13.1 ( 11.1) |
| macro parameters | 19.8 ( 20.4) | 77.6 ( 68.7) | 96.0 ( 83.6) | 94.2 ( 90.7) | 1.4 ( 5.0) |
