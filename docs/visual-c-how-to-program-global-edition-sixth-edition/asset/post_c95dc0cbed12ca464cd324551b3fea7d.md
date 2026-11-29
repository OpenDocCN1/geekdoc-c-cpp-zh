
and ReadString. Make the class that derives from StreamWriter have methods WriteInteger, WriteBoolean and WriteString. Think about how to design the writing methods so that the reading methods will be able to read what was written. Design WriteInteger and WriteBoolean to write strings of uniform size so that ReadInteger and ReadBoolean can read those values accurately. Make sure ReadString and WriteString use the same character(s) to separate strings.

### 17.6 (Reading and Writing Account Information)

Create a program that combines the ideas of Fig. 17.4 and Fig. 17.6 to allow a user to write records to and read records from a file. Add an extra field of type bool to the record to indicate whether the account has overdraft protection.

### 17.7 (Telephone-Number Word Generator)

Standard telephone keypads contain the digits zero through nine. The numbers two through nine each have three letters associated with them (Fig. 17.15). Many people find it difficult to memorize phone numbers, so they use the correspondence between digits and letters to develop seven-letter words that correspond to their phone numbers. For example, a person whose telephone number is 686-2377 might use the correspondence indicated in Fig. 17.15 to develop the seven-letter word “NUMBERS.” Every seven-letter word corresponds to exactly one seven-digit telephone number. A restaurant wishing to increase its takeout business could surely do so with the number 825-3688 (i.e., “TAKEOUT”).

Every seven-letter phone number corresponds to many different seven-letter words. Unfortunately, most of these words represent unrecognizable juxtapositions of letters. It’s possible, however, that the owner of a barbershop would be pleased to know that the shop’s telephone number, 424-7288, corresponds to “HAIRCUT.” The owner of a liquor store would no doubt be delighted to find that the store’s number, 233-7226, corresponds to “BEERCAN.” A veterinarian with the phone number 738-2273 would be pleased to know that the number corresponds to the letters “PETCARE.” An automotive dealership would be pleased to know that its phone number, 639-2277, corresponds to “NEWCARS.”

| Digit | Letter | Digit | Letter |
|-------|--------|-------|--------|
| 2 | A B C | 6 | M N O |
| 3 | D E F | 7 | P R S |
| 4 | G H I | 8 | T U V |
| 5 | J K L | 9 | W X Y Z |

Fig. 17.15 | Letters that correspond to the numbers on a telephone keypad.

Write a GUI program, given a seven-digit number, uses a StreamWriter object to write to a file every possible seven-letter word combination corresponding to that number. There are 2,187 (37) such combinations. Avoid phone numbers with the digits 0 and 1.

### 17.8 (Student Poll)

Figure 8.9 contains an array of survey responses that’s hard-coded into the program. Suppose we wish to process survey results that are stored in a file. First, create a Windows Form that prompts the user for survey responses and outputs each response to a file. Use StreamWriter to create a file called numbers.txt. Each integer should be written using method write. Then add a TextBox that will output the frequency of survey responses. You should modify the code in Fig. 8.9 to read the survey responses from numbers.txt. The responses should be read from the file by using a StreamReader. Class string’s Split method should be used to split the input string into separate responses, then each response should be converted to an integer. The program should continue to read responses until it reaches the end of file. The results should be output to the TextBox.

## Making a Difference Exercise

### 17.9 (Phishing Scanner)

Phishing is a form of identity theft in which, in an e-mail, a sender posing as a trustworthy source attempts to acquire private information, such as your user names, passwords, credit-card numbers and social security number. Phishing e-mails claiming to be from popular banks, credit-card companies, auction sites, social networks and online payment services may look quite legitimate. These fraudulent messages often provide links to spoofed (fake) websites where you’re asked to enter sensitive information.

Visit www.snopes.com and other websites to find lists of the top phishing scams. Also check out the Anti-Phishing Working Group

www.antiphishing.org/

and the FBI’s Cyber Investigations website

https://www.fbi.gov/about-us/investigate/cyber/cyber

where you’ll find information about the latest scams and how to protect yourself.

Create a list of 30 words, phrases and company names commonly found in phishing messages. Assign a point value to each based on your estimate of its likeliness to be in a phishing message (e.g., one point if it’s somewhat likely, two points if moderately likely, or three points if highly likely). Write a program that scans a file of text for these terms and phrases. For each occurrence of a keyword or phrase within the text file, add the assigned point value to the total points for that word or phrase. For each keyword or phrase found, output line one with the word or phrase, the number of occurrences and the point total. Then show the point total for the entire message. Does your program assign a high point total to some actual phishing e-mails you’ve received? Does it assign a high point total to some legitimate e-mails you’ve received?

## Searching and Sorting

### Objectives

In this chapter you will:

- Search for a given value in an array using the linear search and binary search algorithms.
- Sort arrays using the selection and insertion sort algorithms.
- Sort arrays using the recursive merge sort algorithm.
- Determine the efficiency of searching and sorting algorithms in terms of Big O.

![](img/0bb58a0bf8cd9ce396869b1f2d921360_782_0.png)

- 18.1 Introduction
- 18.2 Searching Algorithms
- 18.2.1 Linear Search
- 18.2.2 Binary Search
- 18.3 Sorting Algorithms
- 18.3.1 Selection Sort
- 18.3.2 Insertion Sort
- 18.3.3 Merge Sort
- 18.4 Summary of the Efficiency of Searching and Sorting Algorithms
- 18.5 Wrap-Up

Summary | Terminology | Self-Review Exercises | Answers to Self-Review Exercises | Exercises

### 18.1 Introduction

Searching data involves determining whether a value (referred to as the search key) is present in the data and, if so, finding the value’s location. This chapter presents two popular search algorithms—the simple linear search and the faster, but more complex, binary search. Sorting places data in order, based on one or more sort keys. A list of names could be sorted alphabetically, bank accounts could be sorted by account number, employee payroll records could be sorted by social security number and so on. This chapter introduces two simple sorting algorithms, the selection sort and the insertion sort, and the more efficient, but more complex, merge sort. Figure 18.1 summarizes the searching and sorting capabilities in this book. We include this chapter for the benefit of computer-science students. Most programmers will use the .NET Framework’s built-in searching and sorting capabilities, such as class Array’s BinarySearch and Sort methods and similar capabilities in .NET collections (Chapter 21).

| Chapter | Algorithm | Location |
|---------|-----------|----------|
| Searching Algorithms: | | |
| 18 | Linear Search | Section 18.2.1 |
| | Binary Search | Section 18.2.2 |
| | Recursive Linear Search | Exercise 18.8 |
| | Recursive Binary Search | Exercise 18.9 |
| 21 | BinarySearch method of class Array | Fig. 21.3 |
| | ContainsKey method of class Dictionary<K, T> | Fig. 21.4 |
| Sorting Algorithms: | | |
| 18 | Selection Sort | Section 18.3.1 |
| | Insertion Sort | Section 18.3.2 |
| | Recursive Merge Sort | Section 18.3.3 |
| | Bubble Sort | Exercises 18.5–18.6 |
| | Bucket Sort | Exercise 18.7 |
| | Recursive Quicksort | Exercise 18.10 |
| 18, 21 | Sort method of classes Array | Figs. 18.3 and 21.3 |

Fig. 18.1 | Searching and sorting capabilities in this text.
