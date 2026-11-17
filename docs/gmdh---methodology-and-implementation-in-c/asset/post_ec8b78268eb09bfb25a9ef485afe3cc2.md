
## GMDH-METHODOLOGY AND IMPLEMENTATION IN C

![](img/2d438f11aab79acde5a004f211ec93df_0_0.png)

Editor
Godfrey Onwubolu

Imperial College Press

## GMDH-METHODOLOGY AND IMPLEMENTATION IN C

This page intentionally left blank

## GMDH-METHODOLOGY AND IMPLEMENTATION IN C

Editor
Godfrey Onwubolu
Sheridan Institute of Technology & Applied Learning
Canada

Published by
Imperial College Press
57 Shelton Street
Covent Garden
London WC2H 9HE

Distributed by
World Scientific Publishing Co. Pte. Ltd.
5 Toh Tuck Link, Singapore 596224
USA office: 27 Warren Street, Suite 401-402, Hackensack, NJ 07601
UK office: 57 Shelton Street, Covent Garden, London WC2H 9HE

British Library Cataloguing-in-Publication Data
A catalogue record for this book is available from the British Library.

GMDH-METHODOLOGY AND IMPLEMENTATION IN C
(With CD-ROM)

Copyright © 2015 by Imperial College Press

All rights reserved. This book, or parts thereof, may not be reproduced in any form or by any means,
electronic or mechanical, including photocopying, recording or any information storage and retrieval
system now known or to be invented, without written permission from the Publisher.

For photocopying of material in this volume, please pay a copying fee through the Copyright
Clearance Center, Inc., 222 Rosewood Drive, Danvers, MA 01923, USA. In this case permission to photocopy
is not required from the publisher.

ISBN 978-1-84816-610-3

Typeset by Stallion Press
Email: enquiries@stallionpress.com

Printed in Singapore

## Preface

The group method of data handling (GMDH), which Ivakhnenko introduced, is a typical inductive modeling method that is built on the principles of self-organization. Since its introduction, inductive modeling has been developing and applied to complex systems in several key areas such as prediction, modeling, clustering, system identification, as well as data mining and knowledge extraction technologies, to several fields such as social science, science, engineering, medicine, etc. Since its introduction, attempts have been made to publicise the theory, algorithms, applications, solutions and new developments of GMDH. A dedicated website on GMDH is perhaps the most useful resource center available to researchers and practitioners to find published papers and published computer codes (www.gmdh.net). However, many end-users who have visited this website would have been disappointed because most of the codes are not in a form that could be used without extensively debugging them. In general, it is extremely difficult to find error-free codes on GMDH available for use by researchers and practitioners. Somewhere around 2008 and 2009, a major effort was undertaken to have a central resource base detailing free GMDH codes (http://opengmdh.org/trac/); this was very useful but was later withdrawn by the service providers. Consequently, although GMDH is known to be a powerful inductive modeling method compared with an artificial neural network (ANN), the lack of availability of ready-to-use, error-free codes for GMDH has resulted in this subject remaining relatively unknown to many students, researchers and practitioners.

The main purpose of this book is to fill this gap by making error-free codes available to end-users so that these codes can be used to understand the implementation of GMDH, and then create opportunities for further developments of the variants of GMDH algorithms. The C language has been chosen because it is a basic language commonly taught in computer programming in most universities and colleges, and the compiled versions can be used for more meaningful practical applications where security is necessary. Error-free source codes for this powerful modeling technique, which can be modified to suit your practical needs, are available from this book's accompanying CD free of charge.

At the time of publishing this book on GMDH, a commercial GMDH provider known as GMDH Shell (GS) has emerged.

### Organization of the Chapters

In Chapter 1 an overview of the book in the context of the fundamentals of GMDH is presented. Chapter 2 presents the basic GMDH multilayered algorithm (well known as GMDH-MIA), which is the most common variant used in practice. Chapter 3 presents the GMDH multilayered algorithm using prior information; this is a useful phenomenon since a priori information is utilized to enhance the performance of GMDH-MIA. Chapter 4 presents the GMDH combinatorial algorithm (well known as GMDH-COMBI), which has the limitation that only problems with a small number of variables can be handled using this algorithm. Chapter 5 presents the GMDH harmonic algorithm for handling oscillatory processes. These variants of GMDH are generally known as parametric methods. Chapter 6 deals with the polynomial neural network (PNN) algorithm. The non-parametric GMDH variants are discussed in Chapters 7 and 8. Chapter 7 deals with the GMDH objective cluster analysis (OCA) algorithm. A multiagent (MA) clustering algorithm is presented in Chapter 8. Finally, for time series forecasting and sequential patterns recognition, Chapter 9 covers the GMDH analogues complexing (AC) algorithm.

Overall, Chapters 2-6 present variants of parametric GMDH for modeling; Chapter 7 discusses non-parametric GMDH for clustering, while Chapter 8 focuses on the multiagent clustering algorithm; and in Chapter 9, non-parametric GMDH for time series forecasting and sequential patterns recognition is discussed. Chapter 10 covers the hybrid of GMDH-GA, which is genetic algorithm-based for solving different classes of problems.

In summary, this book presents an overview of the GMDH variants and concentrates on making available workable (error-free) codes in C or C++ for end-users who are ready to use these codes to solve real-life problems.

### Intended Audience

This book provides instructional material for senior undergraduates and entry-point graduate students in computer science, cybernetics, applied mathematics, statistics, engineering and bioinformatics. Additionally, this book is recommended for those who are working in the areas of machine learning, artificial intelligence, complex system modeling and analysis, neural networks and optimization. Researchers who want to know about the fundamentals of classical GMDH-based modeling approaches will find this book very useful as a starting point. Practitioners will also find the book beneficial as it provides materials for those who want to apply methods that work on real-life problems to their challenging applications.

### Resources for Readers

Source codes in C language for Chapters 2–7 and 9 are enclosed in an accompanying CD-ROM to the book; Chapters 8 and 10 are written in a different programming language. All codes were checked that they are in working condition before a decision was made for inclusion in the book.

This page intentionally left blank

## About the Editor

Dr. Godfrey Onwubolu currently teaches and researches in computer-aided design (CAD) using SolidWorks, additive manufacturing (3D printing) as well as inductive modelling and applies these technologies to industries in Toronto, Canada. He holds a BEng degree in mechanical engineering, and both an MSc and PhD from Aston University, Birmingham, England, where he first developed a geometric modeling system for his graduate studies. He worked in a number of manufacturing companies in the West Midlands, England, and he was a professor of manufacturing engineering, having taught courses in design and manufacturing for several years.

He has published several books with international publishing companies, such as Imperial College Press, Elsevier, and Springer-Verlag, and has published over 130 articles in international journals. He is an active Senior Member of both the American Society of Manufacturing Engineers (ASMfgE) and the American Institute of Industrial Engineers (IIE).

This page intentionally left blank
