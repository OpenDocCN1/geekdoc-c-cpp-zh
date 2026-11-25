Compared to a good real-world coding standard, our terminology is underspecified (e.g., what does “critical” really mean?) and the rules overly terse. Similarities between these rules and the JSF++ rules (see §25.6.3) are not accidental; I helped formulate the JSF++ rules. However, the code examples in this book do not conform to the rules below – after all, the book code is not critical embedded systems code.

# General rules

**R100:** Any one function or class shall contain no more than 200 logical source lines of code (non-comments).
_Reason:_ Long functions and long classes tend to be complex and therefore difficult to comprehend and test.

**r101:** Any one function or class should fit on a screen and serve a single logical purpose.
_Reason:_ A programmer looking at only part of a function or class is more likely to overlook a problem. A function that tries to perform several logical functions is likely to be longer and more complex than one that doesn’t.

**R102:** All code shall conform to ISO/IEC 14882:2011(E) standard C++.
_Reason:_ Language extensions or variations from ISO/IEC 14882 are likely to be less stable, to be less well specified, and to limit portability.

# Preprocessor rules

**R200:** No macros shall be used except for source control using #ifdef and #ifndef.
_Reason:_ Macros don’t obey scope and type rules. Macro use is not obvious when visually examining source text.

**R201:** #include shall be used only to include header (*.h) files.
_Reason:_ #include is used to access interface declarations – not implementation details.

**R202:** All #include directives shall precede all non-preprocessor declarations.
_Reason:_ An #include in the middle of a file is more likely to be overlooked by a reader and to cause inconsistencies from a name resolved differently in different places.

**R203:** Header files (*.h) shall not contain non-const variable definitions or non-inline, non-template function definitions.