# TABLE A.1: Microsoft Guidelines for .NET Naming (Continued)

| Type | Convention | Examples |
| :--- | :--- | :--- |
| Event names | Use verbs for event names | Examples: ParentChanged, EnabledChanged, GotFocus, LostFocus |
| Exceptions | Use the Exception suffix for exception names | Examples: ArithmeticException, DivideByZeroException, IndexOutOfRangeException |
| Interfaces | Use the I prefix for interface names. Use nouns, noun phrases, or adjectives that describe behavior for the rest of the name | Examples: ICollection, IComparer, IDictionary, IEnumerable, IEnumerator, IList |
| Methods | Use verbs or verb phrases for method names | Examples: Activate, Close, Invoke, ShowDialog |
| Method parameters | Use descriptive parameter names. Do not use Hungarian notation. Use type-based parameter names sparingly | Examples: bool disposing, object sender |
| Contained Elements | | |
| Properties | Use nouns or noun phrases for property names. Do not use Hungarian notation | Examples: BackColor Font Text Width |
| Static fields | Use nouns, noun phrases, or noun abbreviations for static field names. Use Hungarian notation | Examples: Empty NotDefinedValue |

Hungarian notation has fallen out of favor at Microsoft, so the official word in the .NET community is to avoid Hungarian. Some .NET programmers—ourselves included—continue to use this style; others do not. Feelings run deep on this issue. In a Web log entry for November 14, 2003, a reader of a Web-based copy of this book, Paul Gielens, asked for feedback