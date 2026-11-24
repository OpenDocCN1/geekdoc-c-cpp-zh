# Lesson 2
Adding an Enumerator to a Custom Collection Class

+   - What Is an Enumerator?
+   - What Is the IEnumerable<T> Interface?
+   - What Is the IEnumerator<T> Interface?
+   - Implementing an Enumerator Manually
+   - Implementing an Enumerator by Using an Iterator

C# provides the foreach statement to enable you to iterate through the contents of a collection. The foreach statement generates an enumerator object for a collection that provides the means to obtain each item in turn from the collection. When you define a custom collection class, you must provide a mechanism that the foreach statement can use to generate this enumerator.

This lesson introduces you to enumerators and explains how to implement enumerators in your custom collection classes.

# Objectives

After completing this lesson, you will be able to:

+   - Explain the purpose of an enumerator.
+   - Describe the IEnumerable<T> interface.
+   - Describe the IEnumerator<T> interface.