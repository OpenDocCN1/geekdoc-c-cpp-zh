# C90

> > 15 levels of nested structure or union definitions in a single struct-declaration-list

# C++

The following is a non-normative specification.

> > Levels of nested class, structure, or union definitions in a single struct-declaration-list [256]

Annex Bp2

# Other Languages

Fortran 90 and Common Lisp do not support the lexical nesting of record declarations.

# Common Implementations

Nesting of definitions is part of the language syntax and usually implemented using a table-driven syntax analyzer. Most nested structure and union definitions occur at file scope; that is, they are not nested within other constructs. However, even if a declaration occurs in block scope, it is likely that any internal table limits will not be exceeded by a definition nested to 63 levels. This limit is only half that of nested block levels, even if creating a new level of structure nesting consumes 2 to 3 times as many table entries as a new level of nested block, there is likely to be sufficient table entries remaining to handle a deeply nested structure definition.

# Coding Guidelines

Textual nesting of structure and union definitions is not necessary. C contains a mechanism (typedef names or tags) that removes the need for any textual nesting within structure or union definitions. Is there some optimal level of nesting, or can developers simply create whatever declarations suit them at the time?

The following are some of the benefits of using textually nested definitions:

+   - Having a definition nested within the structure of which it is a subcomponent highlights, to readers, the close association between the two types.

+   - Nested definitions may reduce reader effort (e.g., source code scanning) in locating a needed definition (e.g., the type of a member will be visible in the source next to where the member appears).

+   - If a single instance of a definition is needed, there is no need to create a tag name for it.

Some of the costs of using textually nested definitions include:

+   - Given the typical source code indentation strategies used for nested definitions, it is likely that deeply nested definitions will cause the same layout problems as deeply nested blocks (this issue is discussed elsewhere).

277 limit kind of nesting

+   - There is a reader expectation that a reference to a tag name, either refers to a definition nested within the current definition or that is not nested within any other definition. Such an expectation increases search costs (because the search is performed visually rather than via, say, an editor search command).

+   - C++ compatibility—a structure/union definition is treated as a scope in C++, which means that names defined within it are not visible outside of it. Any references to tags nested within other definitions will cause a C++ translator to issue a diagnostic and the definition will have to be unnested before these references will be acceptable to a C++ translator.

scope kind of

There are also costs and benefits associated with nested definitions, whether such definitions are created through textual occurrence in the source or the use of tag or typedef names. The alternative to using nested definitions is to have a single level of definition (i.e., all structure or union members have a scalar or array type).