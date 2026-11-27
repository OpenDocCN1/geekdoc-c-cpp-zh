# # System to locate job opportunities for graduating students

Suhair Amer and Fei Shen
Department of Computer Science,
Southeast Missouri State University, One University plaza, Cape Girardeau, MO, USA 63701
samer@semo.edu

**Abstract -** this paper explains the analysis, design, implementation and evaluation of web-based prototype that lists computer science and computer information system job opportunities to graduating students from these degrees. It is not a search engine but a non-traditional website that lists links to all search engines that perform specifically this task. The average time to complete this task is 11.20min. The mode is 11min, and the middle is also 11min. The standard deviation is 2.68. The average score they give for interface appeal is 8.0/10.00.

**Keywords -** interaction design, finding a job

# ## 1. Introduction

It used to be that when designing a system, a lot of time and code is devoted to the user interface. This had changed with modern windows mangers, interface builders and toolkits. It used to be that the user interface portion of code was between 29% and 88% [Sutton and Sprague 1978]. Artificial intelligence applications it was about 40% to 50% of code [Fox 1986][ Mittal et al. 1986]. It is believed that user interface software is more difficult than creating other kind of software because it requires iterative design, need to apply software engineering techniques and sometimes multiprocessing is required to deal with asynchronous events [Myers 1992]. Interaction among users and devices have evolved from one-to-one to many-to-many interaction relationship [Grguric et al. 2016]. Many tools have been created to ease interface programming [Harrison and Hi 1989] [Myers 1992]. For example, MacApp tool from Apple can reduce development time by a factor of five [Schnucker 1986]. User-centereded design and having effective user engagement is an important component to a successful system [Smith and Dunckley 2016]. This paper explains the analysis, design, implementation and evaluation of a non-traditional web-based prototype that locates, specifically, computer science

(CS) and computer information systems (CIS) job opportunities for graduating students. The techniques used to analyze, design and evaluate the system were adopted from [Rogers et al. 2011].

# ## 2. Analysis and design

First we identified design goals by asking questions similar to the following:

+   - Does the interface allow people to search CS/CIS related job opportunities?
+   - How long does it take for users to search CS/CIS related job opportunities, and can people maintain high productivity by using this interface?
+   - What happens when an error occurs?
+   - Does this interface provide all functions needed to search for CS/CIS related job opportunities?
+   - How long will take the user to learn how to use the interface?
+   - What kind of support is provided?
+   - Will user enjoy their experience using the interface?
+   - Do they feel this interface helpful?

Next, based on a couple of scenarios 2, use cases were developed. In use Case 1:

+   - Systems displays the options for input job keywords
+   - Systems displays the options for frequent job search keyword tags for selection
+   - Users input the job search keywords in the search box
+   - Users click the "Search Button" for search
+   - System displays all the results list about related job opportunities
+   - Users click the bookmark symbol to bookmark the intended job opportunities.