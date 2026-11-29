![](bbox=[0.085, 0.105, 0.915, 0.455])

FIGURE 1.12 Example blog page with entries on left and links on right.

example, if the blog can be read by visiting the URL http://www.example.com/blog/read, we might guess that the “secret” URL is http://www.example.com/blog/add. Somewhat more security can be achieved by requiring the blogger to log in before adding an entry. A weakness with this approach, as pointed out in the preceding section, is that an eavesdropper might be able to learn the log-in information (eavesdropping might also be used to learn a “secret” URL). This weakness can be overcome by using a secure server and visiting only https-scheme URLs when logging in and adding entries to the blog. Even this level of security can be defeated if the log-in information can be guessed, so for even more security we would force all passwords to conform with certain conventions (e.g., consist of at least eight characters including both a lowercase and an uppercase letter plus at least one digit).

The application we develop will require that the blogger log in before adding an entry, but we won’t require a secure server or password conventions. This is probably an appropriate level of security for this application: we want to discourage people from impersonating the blogger, but the damage if someone does is probably not so great that it requires the additional development effort (and potential problems for users) of additional security measures.

# 1.9 References

Unlike most topics in this textbook, there is no one definitive reference for the history of the Internet. The brief history presented here was culled from a number of sources. A good starting point for further reading is the Internet Society’s list of links to online Internet