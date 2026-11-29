
## Topics in Parallel and Distributed Computing: Introducing Concurrency in Undergraduate Courses

### Edited by

- Sushil K. Prasad
- Anshul Gupta
- Arnold L. Rosenberg
- Alan Sussman
- Charles C. Weems

Acquiring Editor: Todd Green
Editorial Project Manager: Amy Ivernizzi
Project Manager: Mohambal Natarajan
Designer: Alan Stathule

Morgan Kaufmann is an imprint of Elsevier
225 Wyman Street, Waltham, MA 02451 USA
© 2015 Elsevier Inc. All rights reserved.

Except as follows:
Chapter 6: Copyright © 2015 Elsevier Inc. All rights reserved. Sandia Corporation, Contract no. DE-AC04-94AL85000

No part of this publication may be reproduced or transmitted in any form or by any means, electronic or mechanical, including photocopying, recording, or any information storage and retrieval system, without permission in writing from the publisher. Details on how to seek permission, further information about the Publisher's permissions policies and our arrangements with organizations such as the Copyright Clearance Center and the Copyright Licensing Agency, can be found at our website: www.elsevier.com/permissions.

This book and the individual contributions contained in it are protected under copyright by the Publisher (other than as may be noted herein).

## Notices

Knowledge and best practice in this field are constantly changing. As new research and experience broaden our understanding, changes in research methods or professional practices, may become necessary. Practitioners and researchers must always rely on their own experience and knowledge in evaluating and using any information or methods described herein. In using such information or methods they should be mindful of their own safety and the safety of others, including parties for whom they have a professional responsibility.

To the fullest extent of the law, neither the Publisher nor the authors, contributors, or editors, assume any liability for any injury and/or damage to persons or property as a matter of products liability, negligence or otherwise, or from any use or operation of any methods, products, instructions, or ideas contained in the material herein.

## Library of Congress Cataloging-in-Publication Data

A catalog record for this book is available from the Library of Congress.

## British Library Cataloguing in Publication Data

A catalogue record for this book is available from the British Library.

ISBN: 978-0-12-803899-4

For information on all MK publications visit our website at www.mkp.com

![](img/3a2b81c338fc85031426a5c50f88eb20_2_0.png)

## Contributors

- **Steven Bogaerts**
  DePauw University

- **David P. Bunde**
  Knox College

- **Thomas H. Cormen**
  Dartmouth College

- **Victor Eijkhout**
  The University of Texas at Austin

- **Ryan E. Grant**
  Sandia National Laboratories

- **Dan Grossman**
  University of Washington

- **Anshul Gupta**
  IBM Research

- **Stephen L. Olivier**
  Sandia National Laboratories

- **Sushil K. Prasad**
  Georgia State University

- **Suresh Rai**
  Louisiana State University

- **Arnold L. Rosenberg**
  Northeastern University

- **Joshua Stough**
  Washington & Lee University

- **Alan Sussman**
  University of Maryland

- **Jerry L. Trahan**
  Louisiana State University

- **Ramachandran Vaidyanathan**
  Louisiana State University

- **Charles C. Weems**
  University of Massachusetts

## Editor and author biographical sketches

### EDITORS

**Anshul Gupta** is a principal research staff member in the Mathematical Sciences Department at the IBM Thomas J. Watson Research Center. His research interests include sparse matrix computations and their applications in optimization and computational sciences, parallel algorithms, and graph/combinatorial algorithms for scientific computing. He has coauthored several journal articles and conference papers on these topics, a textbook titled “Introduction to Parallel Computing.” He is the primary author of Watson Sparse Matrix Package, one of the most robust and scalable parallel direct solvers for large sparse systems of linear equations.

**Sushil K. Prasad** (BTech 1985, Indian Institute of Technology Kharagpur; MS 1986, Washington State University, Pullman; PhD 1990, University of Central Florida, Orlando; all in computer science/engineering) is a professor of computer science at Georgia State University and Director of the Distributed and Mobile Systems Laboratory. He has carried out theoretical as well as experimental research in parallel and distributed computing, resulting in more than 140 refereed publications, several patent applications, and about $3 million in external research funds as principal investigator and over $6 million overall (National Science Foundation (NSF)/National Institutes of Health/graduate research assistantship/industry). Sushil was honored as an Association for Computing Machinery (ACM) Distinguished Scientist in fall 2013 for his research on parallel data structures and applications. He was the elected chair of the IEEE Technical Committee on Parallel Processing (TCP) for two terms (2007–2011), and received its highest honor in 2012—IEEE TCP Outstanding Service Award. Currently, he is leading the NSF-supported IEEE-TCPP curriculum initiative on parallel and distributed computing with a vision to ensure that all computer science and engineering graduates are well-prepared in parallelism through their core courses in this era of multicore and many-core desktops and handheld devices. His current research interests are in parallel data structures and algorithms, and computation over geo-spatiotemporal datasets over cloud, graphics processing unit (GPU) and multicore platforms. His homepage is www.cs.gsu.edu/prasad.

**Arnold L. Rosenberg** is a research professor in the Computer Science Department at Northeastern University; he also holds the rank of Distinguished University Professor Emeritus in the Computer Science Department at the University of Massachusetts Amherst. Before joining the University of Massachusetts Amherst, Arnold was a professor of computer science at Duke University from 1981 to 1986, and a research staff member at the IBM Thomas J. Watson Research Center from 1965 to 1981. He has held visiting positions at Yale University and the University of Toronto. He was a Lady Davis Visiting Professor at the Technion (Israel Institute of Technology) in 1994, and a Fulbright Senior Research Scholar at the University of Paris-South in 2000. His research focuses on developing algorithmic models and techniques to exploit the new modalities of “collaborative computing” (wherein multiple computers cooperate to solve a computational problem) that result from emerging computing technologies. He is the author or coauthor of more than 170 technical papers on these and other topics in theoretical computer science and discrete mathematics. He is the coauthor of the research book Graph Separators, with Applications and the author of the textbook The Pillars of Computation Theory: State, Encoding, Nondeterminism; additionally, he has served as coeditor of several books. He is a Fellow of the ACM, a Fellow of the IEEE, and a Golden Core member of the IEEE Computer Society. He received an AB degree in mathematics from Harvard College and AM and PhD degrees in applied mathematics from Harvard University. More details are available at http://www.cs.umass.edu/~rsb/.

**Alan Sussman** is a professor in the Department of Computer Science and Institute for Advanced Computer Studies at the University of Maryland. Working with students and other researchers at The University of Maryland and other institutions, he has published over 100 conference and journal papers and received several best paper awards in various topics related to software tools for high-performance parallel and distributed computing, and has contributed chapters to six books. His research interests include peer-to-peer distributed systems, software engineering for high-performance computing, and large-scale data-intensive computing. He is an associate editor of the Journal of Parallel and Distributed Computing, a subject area editor of the journal Parallel Computing, and an associate editor of IEEE Transactions on Services Computing. Software tools he has built have been widely distributed and used in many computational science applications, in areas such as earth science, space science, and medical informatics. He received his PhD degree in computer science from Carnegie Mellon University.

**Charles C. Weems** is co-director of the Architecture and Language Implementation laboratory at the University of Massachusetts. His current research interests include architectures for media and embedded applications, GPU computing, and high-precision arithmetic. Previously he led the development of two generations of a heterogeneous parallel processor for machine vision, called the Image Understanding Architecture, and co-directed initial work on the Scale compiler that was eventually used for the TRIPS architecture. He is the author of numerous articles, has served on many program committees, chaired the 1997 IEEE CAMP Workshop and the 1999 IEEE Frontiers Symposium, co-chaired the IEEE International Parallel and Distributed Processing Symposium (IPDPS) in 1999, 2000, and 2013, was general vice-chair for IPDPS from 2001 to 2005, and co-chaired the Large-Scale Parallel Processing workshop. He has coauthored 26 introductory computer science texts,
