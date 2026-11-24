from .NET programmers about whether they use .NET naming. The majority admitted to using Hungarian notation at least some of the time. You will encounter programmers who advise against using Hungarian. Others advise using it for private names but sticking to the Microsoft guidelines for public symbols. Others use the notation only for user interface controls. You decide: Pick what works for you and your development team, always keeping in mind that the purpose of this notation is to save you time and energy. Where it accomplishes that end, use the notation; where it does not, don’t use the notation.

# A.4 Hungarian Notation

Hungarian notation—often referred to as Hungarian naming—refers to a style of creating meaningful variable names. An MSDN Technical Article gives the following explanation for how this approach got its name:

> > It came to be known as “Hungarian notation” because the prefixes make the variable names look a bit as though they’re written in some non-English language and because Simonyi is originally from Hungary.—Note from Dr. Gui, November 1999

Rather than repeat all the details that are so well described in that technical article, we refer you to a reprint of Charles Simonyi’s original white paper on this naming convention if you wish to learn more. In other words, you will not find an ISO standards committee (or, for that matter, an ANSI, IEEE, or ECMA committee) that dictates which prefixes you can and cannot use. While there are many lists of suggested prefixes, including this appendix, none claim to be the definitive one that supersedes all others.

Hungarian notation is, instead, a style. Lists (such as this one) that call themselves “standards” (or, in our case, “guidelines”) are starting points for project-specific data types because, with few exceptions, every programming project has its own unique set of types. You’ll get the greatest benefits from Hungarian notation on projects where everyone agrees to use the same set of types. It provides a common language so that any team member can look at any code—whether that individual wrote it or it was written by someone else—and read it, understand it, and modify it with a minimum of extra effort.

4. See http://msdn.microsoft.com/library/en-us/dnvsgen/html/hungonotat.asp.