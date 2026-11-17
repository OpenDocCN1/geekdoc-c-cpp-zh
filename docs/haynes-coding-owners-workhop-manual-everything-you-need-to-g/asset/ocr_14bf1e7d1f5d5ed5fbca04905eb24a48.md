![](bbox=[0.06, 0.05, 0.94, 0.5])

After importing the modules we need, we ask the user a few questions on lines 4 to 7. The 'filter' part asks for a word or term that should be filtered out – so headlines containing that text will not be displayed.

On line 9 we set up an infinite loop, and then on lines 10 to 13 we clear the screen using OS-specific routines, as we explored earlier. Lines 15 and 16 are actually part of the same line of code, but broken up using a backslash character for better formatting in this book. These lines do the crucial work: they tell the 'feedparser' Python module to retrieve the RSS data for the subreddit specified by the user, which is then stored in our 'myfeed' object. If the user has entered a non-existent or empty subreddit, however, there will be no items in 'myfeed', so we should quit out – and that's exactly what we check for on lines 18 to 20.

Line 22 sets up a temporary counter variable called 'x', which we use to make sure we're only showing the number of headlines that the user entered on line 5. (Reddit's RSS feeds contain a maximum of 25 headlines, so if the user enters a higher number it won't have an effect.) We increment this 'x' variable as we process each headline, and finish displaying when 'x'

is greater than the 'no_of_items' value that the user entered.

Lines 24 to 36 set up a loop with multiple levels of indentation. This loop goes through every Reddit post (message) in the 'myfeed' data, and then gets the headline ('post.title') and link ('post.link'). We check to see if the user entered a word to filter out on line 25, and if so, we check to see if the headline contains that word on line 26. If not, we display the headline, and optionally the link as well in brackets underneath.

The indented code from line 31 to 33 is executed if the user didn't enter any filter word(s). Finally, on line 38 we make the program pause for a minute, before the next iteration of the infinite loop on line 9 starts and an updated set of headlines is retrieved from the subreddit.

Many websites offer RSS feeds, so you can customise this program to pull all sorts of data from the internet, parse it and display it in different ways. You could make a weather app, for instance, or access sports data and show results. Try searching the web for 'weather RSS' or 'sports RSS' to find some feeds, and for more information about the 'feedparser' module, see the documentation at https://pythonhosted.org/feedparser/.