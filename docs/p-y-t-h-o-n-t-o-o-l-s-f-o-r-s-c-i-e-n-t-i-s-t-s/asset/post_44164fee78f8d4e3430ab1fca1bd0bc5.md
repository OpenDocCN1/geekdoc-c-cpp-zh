
## The Helper Libraries

Helper libraries assist you in using the scientific libraries discussed in this chapter. The ones discussed here help you download data, prepare it for use, and analyze it as quickly as possible.

### Requests

Data wrangling (or munging) refers to the process of transforming data from its “raw” form into a more usable format for analysis. This involves processes such as checking, correcting, remapping, and so on. You can do a lot of this with the pandas library, discussed previously, but first you need to get your hands on the data.

Given that the lion’s share of human knowledge is available online, you’re probably going to need a way to pull data off the World Wide Web. Note that I’m not talking about simply downloading an Excel spreadsheet from an online database, which is easy enough, or about manually copying and pasting text from a web page. I’m referring to automatically extracting and processing content, a process called web scraping. Let’s look at two open source libraries to help with this, requests and Beautiful Soup, and a third, re, that helps you clean and correct the data.

The popular and trusted requests library is designed to make HyperText Transfer Protocol (HTTP) requests simpler and more human friendly. HTTP is the foundation of data communication for the World Wide Web, where hypertext documents include hyperlinks to other resources that users can easily access with, for example, a mouse click or by tapping the screen in a web browser. The requests library comes preinstalled with Anaconda.

Let’s look at an example where you scrape Dr. Martin Luther King, Jr.’s “I Have a Dream” speech from a website (http://www.analytictech.com/mb021/mlk.htm) using Jupyter Notebook:

```
import requests

url1 = 'http://www.analytictech.com/mb021/mlk.htm'
page = requests.get(url1)
```

After importing requests, you provide the url address as a string. You can copy and paste this from the website from which you want to extract text. The requests library abstracts the complexities of making HTTP requests in Python. The get() method retrieves the url and assigns the output to a page variable, which references the Response object the web page returned for the request. This object’s text attribute holds the web page, including the speech, as a readable text string.

At this point, the data is in HyperText Markup Language (HTML), the standard format used to create web pages:

```
<!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML//EN">
<html>
<head>
<meta http-equiv="Content-Type"
content="text/html; charset=iso-8859-1">
<meta name="GENERATOR" content="Microsoft FrontPage 4.0">
<title>Martin Luther King Jr.'s 1962 Speech</title>
</head>
<snip>
<p>I am happy to join with you today in what will go down in
history as the greatest demonstration for freedom in the history
of our nation. </p>
--snip--
```

As you can see, HTML has a lot of tags such as `<head>` and `<p>` that let your browser know how to format the web page. The text between starting and closing tags is called an **element**. For example, the text "Martin Luther King Jr.'s 1962 Speech" is a title element sandwiched between the starting tag `<title>` and the closing tag `</title>`. Paragraphs are formatted using `<p>` and `</p>` tags.
Because these tags are not part of the original text, they should be removed prior to any further analysis, such as natural language processing. To remove the tags, you'll need the Beautiful Soup library.

### Beautiful Soup

Beautiful Soup is an open source Python library for extracting readable data from HTML and XML files. It comes preinstalled with Anaconda.

Let's use Beautiful Soup (simplified as `bs4`) on the HTML file returned by requests in the previous section:

```
import bs4
soup = bs4.BeautifulSoup(page.text, 'html.parser')
p_elems = [element.text for element in soup.find_all('p')]
speech = ' '.join(p_elems)
print(speech)
```

After importing bs4, we call the bs4.BeautifulSoup() method and pass it the string containing the HTML. The soup variable now references a BeautifulSoup object, which means that you can use the find_all() method to locate the speech buried in the HTML document between paragraph tags (<p>). This makes a list, which you can turn into a continuous text string by joining the paragraph elements on a space ( ' '). The (truncated) results follow:

```
I am happy to join with you today in what will go down in
history as the greatest demonstration for freedom in the history
of our nation. Five score years ago a great American in whose
symbolic shadow we stand today signed the Emancipation Proclamation.
This momentous decree came as a great beckoning light of hope to
--snip--
```

You now have text that you can easily read as well as analyze with Python's many language processing tools.

### Regex

No matter where you get your raw data, it will probably contain spelling errors, formatting issues, missing values, and other problems that will keep you from using it immediately. You’ll need to process it in some way, such as reformatting, replacing, or removing certain parts, and you’ll want to do it in bulk. Fortunately, regular expressions provide you with a wide variety of tools for parsing raw text and performing these tasks.

A regular (or rational) expression, usually shortened to regex, is a sequence of characters that specifies a search pattern. You’re probably familiar with these patterns if you’ve ever used “find” or “find and replace” operations in a text editor. Using pattern matching, regex helps you to isolate and extract text you want from text you don’t want.

Regex can do tedious but important things that you’d normally assign to an assistant or technician. For example, it can scan text for information related to your field of study. If you’re a seismologist interested in earthquakes, you can write programs that scan news feeds for reports on these events, grab the data, format it, and store it in a database.

Python has a built-in module called re which you can use to work with regular expressions. Let’s look at an example in which you’re searching texts for 10-digit phone numbers. Within this database, people have entered phone numbers in multiple ways, such as with the area code in parentheses, using dashes, using spaces, and so on, but you want to use 10 consecutive numbers with no spaces. Here’s how re and Python can help you to extract and format the numbers:

```
import re

data = "My phone number: (601)437-4455, also my number: (601) 437-4455, \nagain my number: 601-437-4455, still my number: 601.437.4455"

nums = re.findall(r'([\(]?[1-9][0-9] \.\-\)]{10})[0-9]', data)

print(nums)
```

After importing re and entering the data, you assign a variable, named nums, and call the re.findall() method. This diabolical syntax looks like some kind of code, pun intended, and like any code you must know the key. Without going into the gory details, you’re basically telling the findall() method the following:

- The matched text string might start with the ( symbol or the number one to nine [()?[1-9].
- There can be a number, space, period, dash, or parentheses in between [0-9 \.\-\(])].
- The matched string must contain at least 10 characters {10}.
- Finally, it must end with a number between zero and nine [0-9].

This first attempt finds all the input numbers:

```
['(601)437-4455', '(601) 437-4455', '601-437-4455', '601.437.4455']
```

Next, you need to remove the non-number characters using the re.sub() method, which substitutes a character you provide for the targeted characters. The ^ tells the method to find everything but digits between zero and nine and replace them with nothing, signified by '':

```
nums_nospace = re.sub(r"[^0-9]", "", str(nums))
print(nums_nospace)
```

This produces a continuous string of numbers:

```
6014374455601437445560143744556014374455
```

You can now use list comprehension to loop through this string and extract the 10-digit groupings you desire:

```
phone_list = [nums_nospace[x:x+10] for x in range(0, len(nums_nospace), 10)]
print(phone_list)
```

This yields a list of numbers (as strings) in the format you desire:

```
['6014374455', '6014374455', '6014374455', '6014374455']
```

This simple example demonstrates both the power of regex and the daunting nature of its syntax. In fact, regex is probably the most unPythonic thing in Python. Fortunately, because just about everyone struggles with the syntax, there are a lot of tools, tutorials, books, and cheat sheets available to help you use it.
You can find a nice "how to" tutorial at https://docs.python.org/3/howto/regex.html and at https://realpython.com/regex-python/. Chapter 7 of Al Sweigart's book, Automate the Boring Stuff with Python, 2nd edition (No Starch Press, 2019), provides a high-level overview of pattern matching with regular expressions, and Jeffrey Friedl's Mastering Regular Expressions (O'Reilly, 2006) covers them in-depth. You can find cheat sheets with examples in many places online, including https://learnexample.github.io/python-regex-cheatsheet/. Other websites such as https://regexr.com/ and https://www.regexpal.com/ let you play with regular expressions to learn how they work.

### Dask

Dask is an open source library for parallel computing written in Python. It was developed to scale Python ecosystem libraries such as pandas, NumPy,
