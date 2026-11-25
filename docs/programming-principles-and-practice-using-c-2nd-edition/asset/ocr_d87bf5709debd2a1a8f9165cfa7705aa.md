+   - Reusability
+   - Extensibility
+   - Readability

+   - A good coding standard is better than no standard. We wouldn't start a major (multi-person, multi-year) industrial project without one.
+   - A poor coding standard can be worse than no standard. For example, C++ coding standards that restrict programming to something like the C subset do harm. Unfortunately, poor coding standards are not uncommon.
+   - All coding standards are disliked by programmers, even the good ones. Most programmers want to write their code exactly the way they like it.

# 25.6.2 Sample rules

Here, we would like to give you a flavor of a coding standard by listing some rules. Naturally, we pick rules that we hope will be useful to you. However, we have never seen a real-world coding standard that could be described in fewer than 35 pages, and most are much longer. So, we don't try to give you a complete set of rules here. Furthermore, every good coding standard is designed for a particular application area and for a particular set of programmers. So, we don't make any pretenses of universality.

The rules are numbered and contain a (brief) rationale. Many rules contain examples for easier comprehension. We distinguish between *recommendations*, which a programmer may occasionally decide to ignore, and *firm rules*, which must be followed. In a real set of rules, a firm rule can usually be broken (only) with written permission from a supervisor. Each violation of a recommendation or a firm rule requires a comment in the code. Any exceptions to a rule can be listed in the rule. A firm rule is identified by a capital *R* in its number. A recommendation is identified by a lowercase *r* in its number.

The rules are classified as

+   - General
+   - Preprocessor
+   - Naming and layout
+   - Class rules
+   - Function and expression rules
+   - Hard real time
+   - Critical systems

The "hard real-time" and "critical systems" rules apply only to projects classified as such.