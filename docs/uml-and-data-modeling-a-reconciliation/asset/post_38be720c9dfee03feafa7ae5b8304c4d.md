
years ago) and ultimately influenced the standard and along the way finished this much needed book – a practical handbook.

David has pulled off the impossible – balancing the need to keep the notation familiar enough to data modelers but acknowledge the audience already familiar with UML – and explaining not just the notation, but also the best practices in data modeling as he leads the reader using practical and simple to understand examples. In that sense, David is ‘with the reader’ in his/her journey to use the UML notation (with or without UML tools) effectively for data modeling and architecture. The author’s experience, pragmatism and a community building expertise are well demonstrated in this book. He has even included a historical background of the two communities involved. (We are both showing our years of experience and gray hair!)

This book comes at a time when data modelers, object modelers and semantic web modelers are all beginning to realize the value of modeling and architecture. My hope is that this book brings those communities together, because in this world of big data and deep analytics, and the need to understand both structured and unstructured data – attention to design and architecture is key to building resilient data intensive systems for the mobile and connected world. We are realizing more and more that the value we derive is not just from the programs that run on various devices and servers, but from the underlying data. The better we understand the data, the more we can gain from the designing, using and analyzing internet scale data systems.

David – You have done it! Thanks for taking on this very important work of bridging data modelers and UML modelers, extending the state of the art and for writing about this important notation and technique that will guide data modelers for years to come.

I hope you learn and gain as much from reading this book as I did. Enjoy!

Sridhar Iyengar, an IBM Distinguished Engineer, serves on the OMG Board of Directors and is working on the development and integration of Architecture, Business and IT Modeling standards. He leads the technical strategy for Software Tools & Methods Research at the IBM TJ Watson Research Center. Sridhar is also a member of the IBM Software Group Architecture Board Steering Committee helping drive software tools direction across IBM.

## Preface

> Since Leibnitz there has perhaps been no man who has had a full command of all the intellectual activity of his day. Since that time, science has been increasingly the task of specialists, in fields which show a tendency to grow progressively narrower. A century ago there may have been no Leibnitz, but there was a Gauss, a Faraday, and a Darwin. Today there are few scholars who can call themselves mathematicians or physicists or biologists without restriction.
>
> A man may be a typologist or an acoustician or a colleague. He will be filled with the jargon of his field, and will know all its literature and all its ramifications, but, more frequently than not, he will regard the next subject as something belonging to his colleague three doors down the corridor, and will consider any interest in it on his own part as an unwarrantable breach of privacy.
>
> - Norbert Wiener, Cybernetics; 1948.¹

This book is about two “camps” in the information management world that each represent large bodies of specialized knowledge. Those in each camp suffer from the specialization phenomenon described above by Dr. Wiener. Each seems to be seriously unenlightened about the other.

Data modeling or object modeling? Whose side are you on? Why are there sides? What’s going on here?

After a decade of various people’s trying to represent data structures graphically, the entity/relationship version of the data model was formalized in 1976,² and variations on it have followed. The Unified Modeling Language (UML) was officially released a little over twenty years later, in 1997. Its adherents claim that UML’s “Class Model” is the rightful successor to the data model. Others are not convinced.

The fact of the matter is that the intellectual underpinnings and the orientation of UML’s object-oriented model are very different from those of the data modelers’ entity/relationship model. There appears to be a kind of intellectual “impedance mismatch” between the two approaches.⁴ This is partially technological, as object-oriented programmers attempt to save persistent object data in relational databases—which have significantly different structures from them. It’s also a cultural mismatch, however, coming from significant differences in world views about systems development.⁵ UML, after all, was originally intended to support object-oriented design, while data (entity/relationship) modeling was intended to support the analysis of business structures. These are very different things.

- 1 Norbert Wiener. 1948, 1961. Cybernetics: of Control and Communication in the Animal and the Machine, second edition. (Cambridge, MA, The MIT Press).
- 2 Peter Chen. 1977. “The Entity-Relationship Approach to Logical Data Base Design”. The Q.E.D. Monograph Series: Data Management. Wellesley, MA: Q.E.D. Information Sciences, Inc. This is based on his article, “The Entity-Relationship Model: Towards a Unified View of Data”, ACM Transactions on Database Systems, Vol. 1, No. 1, (March 1976), pages 9-36.
- ³ Object Management Group (OMG). 1997. “UML Specification version 1.1”. (OMG document ad/97-08-11). Published at http://www.omg.org/cgi-bin/doc?ad/97-08-11.
- ♠ The analogy is derived from electrical engineering, where the term “impedance matching” refers to the use of a transformer to make the load (impedance) required on a target device (such as a loudspeaker) match the load produced on a source device (such as an amplifier). This is described in (among other places): American Radio Relay League, 1958. The Radio Amateur’s Handbook: The Standard Manual of Amateur Radio Communication. (Concord, New Hampshire: The Rumford Press).
- ⁴ Ted Neward. 2006. “The Vietnam of Computer Science”, The Blog Ride: Ted Neward’s Technical Blog. June 26, 2006. Retrieved from http://blogs.tedneward.com/2006/06/26/The+Vietnam+Of+Computer+Science.aspx, 7/10/2011.
- ⁵ Scot Ambler. 2009 “The Cultural Impedance Mismatch”, The Data Administration Newsletter. August 1, 2009. Available at: http://www.tdan.com/view-articles/11066.

In 1960, my father observed that up until about 1949, he knew everything there was to know about radio technology. Never again would he be able to say that.

In 1969, when I began my career in information technology, the body of knowledge I looked forward to mastering seemed pretty formidable. I had learned Fortran in college, but now I would have to master Basic and COBOL. And then there was IBM's Job Control Language, which was required if I was to use the operating system. This was too much!

Little did I know...

What ultimately happened was that a very large proportion of what is to be known now in this industry concerns things that did not exist in 1969. Each of the two “camps” being alluded to in this book is responsible for a profoundly huge body of relatively new knowledge. Each body of knowledge and its associated disciplines have come into existence only in the last 40 years—but each is immense. Maintaining mastery of either is sufficiently challenging that it is easy to ignore those in other—even adjacent—disciplines.

Moreover, the interaction of the two disciplines has also followed Dr. Wiener's prediction:

> “These specialized fields are continually growing and invading new territory. The result is like what occurred when the Oregon country was being invaded simultaneously by the United States settlers, the British, the Mexicans, and the Russians—an inextricable tangle of exploration, nomenclature, and laws.”26

We all, however, ignore those adjacent disciplines at our peril. It behooves data modelers to learn enough about object-oriented design to understand the implications of the assertions made in their models. It would also benefit object-oriented designers to understand enough about the challenges of data and database administration to be able to make sense out of the data-oriented specifications (and problems) they have to respond to.

More significantly, both groups are encouraged at least to understand the differences between their worlds if they are to fully understand how business requirements can become system requirements.
