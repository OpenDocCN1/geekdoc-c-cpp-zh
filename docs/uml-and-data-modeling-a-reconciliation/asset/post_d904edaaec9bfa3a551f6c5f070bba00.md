
different mail systems was demonstrating the utility of broad based electronic communications between people.<sup>127</sup>

By 1990 when the ARPANET itself was finally decommissioned, TCP/IP had supplanted or marginalized most other wide-area computer network protocols worldwide, and IP was well on its way to becoming _the_ bearer service for the global information infrastructure.

## The World Wide Web

In 1980, Tim Berners-Lee took a software consulting job with CERN, the Swiss/French nuclear research center. Among other things, he wrote a program for his own purposes to help him keep track of connections among various people, computers, and projects in the lab. He called it “Enquire,” short for _Enquire Within upon Everything_, a musty old book of Victorian advice he noticed as a child in his parents’ house outside London.

This got him to thinking,

> “Suppose all the information stored on computers everywhere were linked. Suppose I could program my computer to create a space in which anything could be linked to anything. All the bits of information in every computer at CERN, and on the planet would be available to me and to anyone else. There would be a single, global information space.”

> “Once a bit of information in that space was labeled with an address, I could tell my computer to get it. By being able to reference anything with equal ease, a computer could represent associations between things that might seem unrelated but did, in fact, share a relationship. A web of information would form.”<sup>128</sup>

<sup>127</sup> Barry M. Leiner _et. al. op. cit._

<sup>128</sup> Berners-Lee, Tim. 2000. _Weaving the Web: The original Design and Ultimate Destiny of the World Wide Web_. (New York: HarperCollins). 4.

This was at about the same time that the Internet had come into existence, making such a “web” possible. But the network alone was not sufficient. What was needed was a way to label and refer to each of those pieces of information. If you were reading something and wanted to refer to something else, mechanisms were required to make that possible.

As time went on, his requirements for improvement to “Enquire” became clearer. “In addition to keeping track of relationships between all the people, experiments, and machines, I wanted to access different kinds of information, such as a researcher's technical papers, the manuals for different software modules, minutes of meetings, hastily scribbled notes, and so on...

“What I was looking for fell under the general category of documentation systems—software that allows documents to be stored and later retrieved.” Until now, however, examples of products in that category didn’t work well, because the software that provided the facility required researchers to fit their work to the system. “I would have to create a system with common rules that would be acceptable to everyone. This meant as close as possible to no rules at all.”

“This notion seemed impossible until I realized that the diversity of different computer systems and networks could be a rich resource—something to be represented, not a problem to be eradicated. The model I chose for my minimalist system was hypertext.”<sup>129</sup>

This had in fact already been described fifteen years earlier. At the same time that ARPANET was being developed, visionaries were imagining just what life with these networked computers might look like. All major histories of what we now call hypertext start in 1945, when Vannevar Bush wrote an article in The Atlantic magazine called “As We May Think,” about a futuristic device he called a “Memex.”<sup>130</sup> Starting in 1963, Ted Nelson developed a model for creating and using linked content he called “hypertext” and “hypermedia”. (The first published reference to it was in 1965.”) He later worked with Andries van Dam to develop the Hypertext Editing System in 1967 at Brown University.

“I happened to come along,” wrote Mr. Berners-Lee, “with time and the right interest and inclination, after hypertext and the Internet had come of age. The task left to me was to marry them together.”<sup>132</sup>

<sup>129</sup> Ibid. 15.

<sup>130</sup> Vannevar Bush. 1945. “As We May Think”. The Atlantic. July, 1945. Retrieved 8/2/2011 from http://www.theatlantic.com/magazine/archive/1945/07/as-we-may-think/3881/.

<sup>131</sup> Lauren Wedeles. 1965. “Professor Nelson Talk: Analyzes P.R.I.D.E.” Vassar Miscellany News. Retrieved 8/2/2011 from http://faculty.vassar.edu/mijoyce/MiscNews_Feb65.html

<sup>132</sup> Ibid., 5-6.

The system had to have one other characteristic. It had to be decentralized. “That would be the only way a new person somewhere could start to use it without asking for access from anyone else.”<sup>133</sup>

Thus, the **World Wide Web** became a network of interconnected *documents*, each of which is located at a uniquely identifiable *web site*, consisting of one or more *web pages*.

A Web page is made available to the World Wide Web via the *hypertext markup language*, otherwise known as **HTML**. This is the publishing *language* of the World Wide Web, and contains the commands necessary to retrieve a desired document, transmit it and present it on the recipient’s computer. The first version of this was invented by Mr. Berners-Lee in 1991.

Web pages are maintained on computers that each play the role of *web server*. That is, the documents are stored there, and the HTML code required to retrieve and send them are also maintained there. Someone looking to retrieve a document has computer software called a *web browser*. A requester specifies the desired web site via such a web browser, whereupon that browser uses the Internet to 1) locate the Web Server where the desired web pages are stored, 2) retrieve the pages, and 3) (under the control of the included HTML code and any other bits of program code that may have been included) display it on the requestor’s machine. That is, the HTML code may be embedded with and be some small programs that enhance the display process and make possible interactions with the user.

Indeed the development of the Java object-oriented language by Sun Microsystems in 1995 made the kinds of code required to enhance a web page much easier than was possible before, largely because it has fewer implementation-specific dependencies.

In his original vision, Mr. Berners-Lee stipulated, “Once a bit of information in that space was labeled with an address...” The question now was what should that address look like?

To refer to a location on the Internet required knowing that location’s **IP (Internet Protocol) address**. As described above, this is the number that uniquely identifies a node. For hypertext to retrieve something from a node, its IP address is required.

To make the address more meaningful to the humans who are looking for information there, however, Mr. Berners-Lee imagined a **Universal Resource Identifier (URI)** that would identify each web site. This is also referred to as a *domain name*. This would be a meaningful set of words that would provide a human readable label as a synonym for that IP address. The group of his colleagues that he gathered together to manage the World Wide Web (the **World Wide Web Consortium** or the **W3C**) vetoed that term for it and the label has been known ever since as the **Uniform Resource Locator (URL)**. This is how the hyper-text-equipped **World Wide Web** refers to other “documents” to be retrieved as part of this document.

Mapping of a URL to an IP address is done via the **Domain Name System (DNS)**. Note that the requested URL consists of four components. For example, the URL, *http://henriettahay.com/women/99mar12.htm* consists of:

- **http://** – “tells your PC what protocol (what language so to speak) to use talking with this site. In this case, you are using HTTP (HyperText Transfer Protocol).”<sup>134</sup>
- **henriettahay.com** – the **domain name**. This is the “name” of the site, a unique name, understandable to humans, and ending with “.com”, “.edu”, “.gov”, etc. This is what the Domain Name System maps to an IP address. In this case, Henrietta Hay is a columnist for the Grand Junction, Colorado *Daily Sentinel*. This is the web site where the columns she has written are kept.
- **/women** – one or more directories on the web site. The web request directs the web server to go to this directory to find the page. In this example “/women” is the directory on Henrietta Hay’s site where you will find her columns on the subject of women’s politics.

