# # STL String Classes

STL supplies a template class that is especially designed for string operations. std::basic_string<T> is used popularly in its two template specializations:

+   - std::string: A char-based specialization of std::basic_string that is used for the manipulation of simple character strings.

+   - std::wstring: A wchar_t-based specialization of std::basic_string that is used for the manipulation of wide character strings and that is typically used to store Unicode characters that support symbols from different languages.

This utility class is extensively discussed in Lesson 16, “The STL String Class,” where you will see how it makes working with and manipulating strings really simple.

# ## Summary

In this lesson, you learned the concepts on which STL containers, iterators, and algorithms are based. You were introduced to basic string<T>, which is discussed in detailed in the upcoming lesson. Containers, iterators, and algorithms are some of the most important concepts in the STL, and having a thorough understanding of them will help you efficiently use STL in your applications. Lessons 17 through 25 explain the implementation of these concepts and their application in greater detail.

# ## Q&A

Q. I need to use an array. I don’t know how many elements it needs to contain. What STL container should I use?
A. std::vector or std::deque would be perfectly suited to this requirement. Both manage memory and can dynamically scale themselves to an application’s increasing requirements.

Q. My application has a requirement that involves frequent searches. What kind of container should I choose?
A. An associative container like std::map or std::set or the unordered variants thereof are most suited to requirements that involve frequent searches.

Q. I need to store key/value pairs for quick lookup. However, the use case may result in multiple keys that are not unique. What container should I choose?
A. An associative container of type std::multimap is suited to this requirement. multimap can hold non-unique key/value pairs and can offer the quick lookup that is characteristic of associative containers.

Q. An application needs to be ported across platforms and compilers. There is a requirement for a container that helps in a quick lookup based on a key. Should I use std::map or std::hash_map?
A. Portability is an important constraint, and using standard-compliant containers is necessary. hash_map is not part of the C++ standard and therefore may not be supported across all platforms relevant to your application. Use std::unordered_map instead.