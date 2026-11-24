content is between the `<article> ... </article>` tags. Each square that you see on the web page in Figure 3-5 is called a *card*, and each card is defined as a link in `<a> ... </a>` tags.

![](bbox=[0.25, 0.17, 0.88, 0.45])

FIGURE 3-5: Sample page used for web scraping.

Figure 3–6 shows some of the HTML code for the page in Figure 3–5. We’re showing code for only the first two links in the page, but all the links follow the same structure, and they are all contained in the section denoted by a pair of `<article> ... </article>` tags.

```
60 <body>
61 <h1>Python 3 Cheat Sheets</h1>
62 <article class="card256">
63 <a href="https://realpython.com/python-3-reference-cheat-sheet-for-beginners/"
64 <img src="images/literals256.jpg" alt="Python Basics Cheat Sheet">
65 <span class="caption">Python 3 Cheat Sheet</span>
66 </a>
67 </article>
68 <article class="card256">
69 <a href="https://alisonsimeon.me/datascience/python/beginner/"
70 <img src="images/beginner256.jpg" alt="Python Beginner Cheat Sheet"
71 <span class="caption">Python Beginner Cheat Sheet</span>
72 </a>
73 </article>
74 <article class="card256">
75 <a href="https://alisonsimeon.me/datascience/python/cheatography/"
76 <img src="images/cheatography256.jpg" alt="Python Cheatography Cheat Sheet"
77 <span class="caption">Python Cheatography Cheat Sheet</span>
78 </a>
79 </article>
80 <article class="card256">
81 <a href="https://alisonsimeon.me/datascience/python/datquest/"
82 <img src="images/datquest256.jpg" alt="Datquest Python Cheat Sheet"
83 <span class="caption">Datquest Python Cheat Sheet</span>
84 </a>
85 </article>
```

FIGURE 3-6: Some of the code from the sample page for web scraping.