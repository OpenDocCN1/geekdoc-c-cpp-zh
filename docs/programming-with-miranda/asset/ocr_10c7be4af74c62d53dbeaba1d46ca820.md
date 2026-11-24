Such an inspection reveals that the matching requirements of the new meta-characters are in fact quite similar to that of matching a single character.

# Ranges

One method of treating a ranged regular expression element is to expand it into a list of valid characters, then check whether the current line position matches any of the characters in the list by using the function member (introduced in Chapter 3). For example the range "[b-e]" can be expanded into the range list "bcde" and "[a-d_1-3]" can be expanded to "abcd_123".

With this approach, a single actual value has the same representation as a single item range, for example "a" and "[a]" will both be represented as "a".

# Negative ranges

Negative ranged regular expression elements such as "[~a-d]" (which imply that a single character should be chosen which may be any character except those in the range) can be treated in one of two ways:

+   1. A range list could be generated with all the values that are not in [a-d], that is ['e' , 'f' , ...] , and member can be used as a test for equality.

+   2. The range list [a-d] could be expanded to "abcd" and the truth value returned by member subsequently inverted.

Both options are equally valid. The first option probably requires extra initial work to construct the range list. The latter requires either additional match types NOT_ONCE and NOT_ZERO_MORE or an additional component to the regular expression tuple that indicates what to do with the result of member. The design followed here is the second option (using an additional tuple element) for reasons now discussed.

# Any

On inspection it can be seen that the "." meta-character is really a convenient shorthand for the range "[\0 - \127]", which could be expanded accordingly. An alternative approach is to consider it in terms of "not matching nothing", that is given member returns False for the empty list ([]) then "." really corresponds to the test ((~) . (member [])).