
The present focus is on improving techniques for Aggregate Event structural composition. However, we are also making progress along other dimensions, and hope to be able to distribute a KATIE prototype in the near future.

## Conclusions

This chapter presents the advantages of system-wide macro facilities and reviews existing approaches. We then propose a new and more powerful model based on Aggregate Events. This model extends high-level event architectures (such as Apple Events and HP NewWave) by infusing multi-level structure into the event history. By more closely matching the event history to the user's task structure, the Aggregate Event model produces scripts which are more robust, more intuitive, and more efficient than present methods. The new model also allows the user to apply any available history-based support (such as Undo, or macro recording and playback) to any level of her task. Additional benefits range from improved script matching and error recovery to low-level support for anticipation feedback and gesture recognition. Although some important design issues still remain, preliminary results have been quite promising. With Aggregate Events, system-wide macro facilities should match or even surpass the power of application-specific approaches, and serve as a viable platform for complex, demonstrational, end-user programming.

## Acknowledgments

This research was funded partially by NSF grant number IRI-9020089 and partially by the Avionics Lab, Wright Research and Development Center, Aeronautical Systems Division (AFSC), U.S. Air Force, Wright-Patterson AFB, OH, 45433-6543 under Contract F33615-90-C-1465, Arpa Order No. 7597.

The views and conclusions contained in this document are those of the authors and should not be interpreted as representing the official policies, either expressed or implied, of the U.S. Government.

## Yellow Pages Ad Conceptual Structure

(A 'Display-Ad')

Advertiser: (A Title)

Text: Harnum Crane Service

(A Slogan)

Text: 18 To 100 Ton Hydraulic

Body:

(A Slogan)

Text: Up To 240 Feet Of Boom

(A Crane-Illustration)

(An 'Address')

Street: 869 Woburn St

City: Wilmington

## Yellow Pages Ad

HARNUM CRANE SERVICE
18 TO 100 TON HYDRAULIC
UP TO 240 FEET OF BOOM
WILMINGTON 658-5220 WINCHESTER 729-9620
869 WOBURN ST. WILMINGTON

## Yellow Pages Listing Ad

HARNUM CRANE SERVICE
18 To 100 Ton Hydraulic
Up To 240 Feet Of Boom
869 Woburn St., Wilmington
Wilmington....................658-5220
Winchester....................729-9620

## Making Programming Accessible to Visual Problem Solvers

Henry Lieberman

### Introduction

Graphic designers, architects, multimedia designers, animators and users of CAD/CAM systems are experts in visual problem solving. To date, computer-based graphic editing tools provide these people with the means to display and edit visual representations of their designs, but provide little explicit support for the problem-solving processes that visual designers perform. A study of how knowledge is actually communicated in visual design domains shows that visual designers rely heavily on the generation and critique of visual examples. Programming by demonstration is a technique that permits the construction of programs directly from the presentation of graphical examples, together with some explanation of them. This paper presents a scenario of how a particular demonstrational technique, graphical annotation, can be used to convey the structure of a design to permit a system to perform layout tasks automatically.

The goal of a graphic designer or multimedia designer is often to create a graphic artifact that serves to communicate some information to a viewer. The designer must encode his or her communication intentions in some structured representation of media objects that reside in a graphical editor.

### Representing An Example Design: A Yellow Pages Advertisement

The problem is that the current generation of graphic editors keeps only the results of design choices, that is, only the arrangement of media elements the designer has chosen. This is fragile, because if any of the assumptions responsible for the current set of graphic choices changes, the design may no longer be valid as a solution to its communication goals. If, for example, the amount of space on the screen or page changes, the correct response to such a change is not simply to stretch or shrink the design, but to change decisions about typeface, aspect ratio or placement of elements. The designer must redesign the artifact "as if" the new situation had been present from the beginning, while preserving as much of the original reasoning [not necessarily the original data] as possible. This process is tedious and error-prone, and it is here that computer assistance could be of real help to the designer.

Culturally, designers are comfortable with direct manipulation of the visual elements of a design, and not comfortable at all with textual input of abstract concepts. So a possible approach might be to use concrete visual examples as the representation of abstract concepts in the domain of visual design.

I will use as an example design an advertisement from the Yellow Pages telephone directory (see Figure 1). This format is known as a display ad. Subtle decisions concerning typefaces and placement are made to emphasize certain aspects of the information and maintain stylistic consistency. It is the task of communicating those decisions from the designer to the machine that poses the challenge for constructing intelligent design assistants.

An important component of the representation activity that knowledge engineers do involves establishing the structure of the concept domain. Part-whole hierarchies indicate relationships between components of the design. An inheritance hierarchy links more specific to more general concepts. These are expressed in terms of a textual object-oriented description language, of which a sample appears below.

```
(defob yellow-pages-ad)
```

```
(defob graphic-ad-component () (ad-component graphic))
```

```
(defob display-ad
  ((advertiser (a 'graphic-ad-component))
   (body (a 'graphic-ad-component))
   (information (a 'graphic-ad-component))))
(yellow-pages-ad))
```

```
(defob listing-ad
  ((advertiser (a 'graphic-ad-component))
   (address (a 'graphic-ad-component))
   (phone-number (a 'graphic-ad-component))))
(yellow-pages-ad))
```

Writing such descriptions is problematic for graphic designers as a means of communicating the conceptual information in a design. The syntax is difficult to remember, and the connections between the concepts and the graphic elements are not immediately apparent.

We propose an alternative. We would like to allow the designer to communicate taxonomic knowledge about a design by annotating concrete graphical examples with what we will call *meta-graphics*, graphic objects whose purpose is to describe other graphic objects in the editor. *Meta-graphic editors* can distinguish between object-level graphics and meta-graphics, either indicated explicitly by the user, or through a visual parser, such as found in [Lakin 87] or [Weitzman 92]. They can provide the ability to attach knowledge structures to meta-graphics that can be used in automated design systems.

![](img/51caaf34f55bf35295cd6b52b928f8ff_471_0.png)

Figure 1. Example Yellow Pages advertisement

### Meta-Graphic Annotations Communicate The Structure Of Designs

Callouts are textual meta-graphic labels introduced into a picture to serve as visual pointers to the conceptual function of graphic elements in a design. In Figure 2, the user annotates the yellow pages ad by attaching graphic labels to each element, using the same operations provided by the graphical editor. Note that labels themselves can be labeled, to produce multilayered structures.

Figure 2. A meta-graphic annotation of a Yellow Pages ad

![](img/51caaf34f55bf35295cd6b52b928f8ff_472_0.png)

The task of the meta-graphic editor is to build associations between the conceptual structure of the design and the primitive graphic elements, such as lines, text, or bitmaps, and attributes of those elements, such as fonts and color. Figure 3 illustrates the graphic structure for our example ad, seen through an inspector [or browser] interface.
