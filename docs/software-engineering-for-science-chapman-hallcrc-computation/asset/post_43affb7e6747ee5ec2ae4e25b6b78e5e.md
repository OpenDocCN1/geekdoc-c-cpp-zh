
## SOFTWARE ENGINEERING FOR SCIENCE

## Chapman & Hall/CRC Computational Science Series

### SERIES EDITOR

Horst Simon
Deputy Director
Lawrence Berkeley National Laboratory
Berkeley, California, U.S.A.

### PUBLISHED TITLES

- COMBINATORIAL SCIENTIFIC COMPUTING
  Edited by Uwe Naumann and Olaf Schenk
- CONTEMPORARY HIGH PERFORMANCE COMPUTING: FROM PETASCALE TOWARD EXASCAL
  Edited by Jeffrey S. Vetter
- CONTEMPORARY HIGH PERFORMANCE COMPUTING: FROM PETASCALE TOWARD EXASCAL, VOLUME TWO
  Edited by Jeffrey S. Vetter
- DATA-INTENSIVE SCIENCE
  Edited by Terence Critchlow and Kerstin Kleese van Dam
- THE END OF ERROR: UNUM COMPUTING
  John L. Gustafson
- FROM ACTION SYSTEMS TO DISTRIBUTED SYSTEMS: THE REFINEMENT APPROACH
  Edited by Lugia Petre and Emil Sekerinski
- FUNDAMENTALS OF MULTICORE SOFTWARE DEVELOPMENT
  Edited by Victor Pankratius, Ali-Reza Adl-Tabatabai, and Walter Tichy
- FUNDAMENTALS OF PARALLEL MULTICORE ARCHITECTURE
  Yan Solihin
- THE GREEN COMPUTING BOOK: TACKLING ENERGY EFFICIENCY AT LARGE SCALE
  Edited by Wu-chun Feng
- GRID COMPUTING: TECHNIQUES AND APPLICATIONS
  Barry Wilkinson
- HIGH PERFORMANCE COMPUTING: PROGRAMMING AND APPLICATIONS
  John Levesque with Gene Wagenbreth
- HIGH PERFORMANCE PARALLEL I/O
  Prabhat and Quincey Koziol

### PUBLISHED TITLES CONTINUED

- HIGH PERFORMANCE VISUALIZATION:
  ENABLING EXTREME-SCALE SCIENTIFIC INSIGHT
  Edited by E. Wes Bethel, Hank Childs, and Charles Hansen
- INDUSTRIAL APPLICATIONS OF HIGH-PERFORMANCE COMPUTING:
  BEST GLOBAL PRACTICES
  Edited by Anwar Osseyran and Merle Giles
- INTRODUCTION TO COMPUTATIONAL MODELING USING C AND
  OPEN-SOURCE TOOLS
  José M Garrido
- INTRODUCTION TO CONCURRENCY IN PROGRAMMING LANGUAGES
  Matthew J. Sottile, Timothy G. Mattson, and Craig E Rasmussen
- INTRODUCTION TO ELEMENTARY COMPUTATIONAL MODELING: ESSENTIAL
  CONCEPTS, PRINCIPLES, AND PROBLEM SOLVING
  José M. Garrido
- INTRODUCTION TO HIGH PERFORMANCE COMPUTING FOR SCIENTISTS
  AND ENGINEERS
  Georg Hager and Gerhard Wellein
- INTRODUCTION TO REVERSIBLE COMPUTING
  Kalyan S. Perumalla
- INTRODUCTION TO SCHEDULING
  Yves Robert and Frédéric Vivien
- INTRODUCTION TO THE SIMULATION OF DYNAMICS USING SIMULINK*
  Michael A. Gray
- PEER-TO-PEER COMPUTING: APPLICATIONS, ARCHITECTURE, PROTOCOLS,
  AND CHALLENGES
  Yu-Kwong Ricky Kwok
- PERFORMANCE TUNING OF SCIENTIFIC APPLICATIONS
  Edited by David Bailey, Robert Lucas, and Samuel Williams
- PETASCALE COMPUTING: ALGORITHMS AND APPLICATIONS
  Edited by David A. Bader
- PROCESS ALGEBRA FOR PARALLEL AND DISTRIBUTED PROCESSING
  Edited by Michael Alexander and William Gardner
- SCIENTIFIC DATA MANAGEMENT: CHALLENGES, TECHNOLOGY, AND DEPLOYMENT
  Edited by Arie Shoshani and Doron Rotem
- SOFTWARE ENGINEERING FOR SCIENCE
  Edited by Jeffrey C. Carver, Neil P. Chue Hong, and George K. Thiruvathukal

![](img/4b15c73ed864041fd1601b6ff3807ae0_3_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## SOFTWARE ENGINEERING FOR SCIENCE

Edited by
Jeffrey C. Carver
University of Alabama, USA

Neil P. Chue Hong
University of Edinburgh, UK

George K. Thiruvathukal
Loyola University Chicago, Chicago, Illinois

CRC Press
Taylor & Francis Group
Boca Raton London New York
CRC Press is an imprint of the informa business
Taylor & Francis Group, an informa business
A CHAPMAN & HALL BOOK

www.ebook3000.com

MATLAB® is a trademark of The MathWorks, Inc. and is used with permission. The MathWorks does not warrant the accuracy of the text or exercises in this book. This book’s use or discussion of MATLAB® software or related products does not constitute endorsement or sponsorship by The MathWorks of a particular pedagogical approach or particular use of the MATLAB® software.

CRC Press
Taylor & Francis Group
6000 Broken Sound Parkway NW, Suite 300
Boca Raton, FL 33487-2742

© 2017 by Taylor & Francis Group, LLC
CRC Press is an imprint of Taylor & Francis Group, an Informa business

No claim to original U.S. Government works

Printed on acid-free paper
Version Date: 20160817

International Standard Book Number-13: 978-1-4987-4838-3 (Hardback)

This book contains information obtained from authentic and highly regarded sources. Reasonable efforts have been made to publish reliable data and information, but the author and publisher cannot assume responsibility for the validity of all materials or the consequences of their use. The authors and publishers have attempted to trace the copyright holders of all material reproduced in this publication and apologize to copyright holders if permission to publish in this form has not been obtained. If any copyright material has not been acknowledged please write and let us know so we may rectify in any future reprint.

Except as permitted under U.S. Copyright Law, no part of this book may be reprinted, reproduced, transmitted, or utilized in any form by any electronic, mechanical, or other means, now known or hereafter invented, including photocopying, microfilming, and recording, or in any information storage or retrieval system, without written permission from the publishers.

For permission to photocopy or use material electronically from this work, please access www.copyright.com (http://www.copyright.com/) or contact the Copyright Clearance Center, Inc. (CCC), 222 Rosewood Drive, Danvers, MA 01923, 978-750-8400. CCC is a not-for-profit organization that provides licenses and registration for a variety of users. For organizations that have been granted a photocopy license by the CCC, a separate system of payment has been arranged.

Trademark Notice: Product or corporate names may be trademarks or registered trademarks, and are used only for identification and explanation without intent to infringe.

## Library of Congress Cataloging-in-Publication Data

Names: Carver, Jeffrey, editor. | Hong, Neil P. Chue, editor. |
Thiruvathukal, George K. (George Kuriakose), editor.
Title: Software engineering for science / edited by Jeffrey Carver, Neil P.
Chue Hong, and George K. Thiruvathukal.
Description: Boca Raton: Taylor & Francis, CRC Press, 2017. | Series:
Chapman & Hall/CRC mathematical sciences ; 30 | Includes bibliographical references
and index.
Identifiers: LCCN 2016022277 | ISBN 9781498748383 (alk. paper)
Subjects: LCSH: Science--Data processing. | Software engineering.
Classification: LCC Q183.5 S74 2017 | DDC 005.1--dc23
LC record available at https://lccn.loc.gov/2016022277

Visit the Taylor & Francis Web site at
http://www.taylorandfrancis.com
and the CRC Press Web site at
http://www.crcpress.com

## Contents

- List of Figures ......... xv
- List of Tables ......... xvii
- About the Editors ......... xix
- List of Contributors ......... xxi
- Acknowledgments ......... xxv
- Introduction ......... xxvii
- 1 Software Process for Multiphysics Multicomponent Codes ......... 1
  Anshu Dubey, Katie Antypas, Ethan Coon, and Katherine Riley
- 1.1 Introduction ......... 2
- 1.2 Lifecycle ......... 3
- 1.2.1 Development Cycle ......... 4
- 1.2.2 Verification and Validation ......... 4
- 1.2.3 Maintenance and Extensions ......... 6
- 1.2.4 Performance Portability ......... 7
- 1.2.5 Using Scientific Software ......... 7
- 1.3 Domain Challenges ......... 8
- 1.4 Institutional and Cultural Challenges ......... 9
- 1.5 Case Studies ......... 12
- 1.5.1 FLASH ......... 12
- 1.5.1.1 Code Design ......... 12
- 1.5.1.2 Verification and Validation ......... 14
- 1.5.1.3 Software Process ......... 16
- 1.5.1.4 Policies ......... 18
- 1.5.2 Amanzi/ATS ......... 19
- 1.5.2.1 Multiphysics Management through Arcos ......... 20
- 1.5.2.2 Code Reuse and Extensibility ......... 21
- 1.5.2.3 Testing ......... 21
- 1.5.2.4 Performance Portability ......... 22
- 1.6 Generalization . . . . . . . . . . . . . . . . . . . . 23
- 1.7 Additional Future Considerations . . . . . . . . . . . 25

## 2 A Rational Document Driven Design Process for Scientific Software . . . . . . . . . . . . . . . . . . . . 27

W. Spencer Smith

- 2.1 Introduction . . . . . . . . . . . . . . . . . . . . . . . . . . 27
- 2.2 A Document Driven Method . . . . . . . . . . . . . . . . . . . . 31
- 2.2.1 Problem Statement . . . . . . . . . . . . . . . . . . . . . . 32
- 2.2.2 Development Plan . . . . . . . . . . . . . . . . . . . . . . 33
- 2.2.3 Software Requirements Specification (SRS) . . . . . . . . . . 34
- 2.2.4 Verification and Validation (V&V) Plan and Report . . . . . . 35
- 2.2.5 Design Specification . . . . . . . . . . . . . . . . . . . . 37
- 2.2.6 Code . . . . . . . . . . . . . . . . . . . . . . . . . . . . 39
- 2.2.7 User Manual . . . . . . . . . . . . . . . . . . . . . . . . 40
- 2.2.8 Tool Support . . . . . . . . . . . . . . . . . . . . . . . . 41
- 2.3 Example: Solar Water Heating Tank . . . . . . . . . . . . . . . 41
- 2.3.1 Software Requirements Specification (SRS) . . . . . . . . . . 42
- 2.3.2 Design Specification . . . . . . . . . . . . . . . . . . . . 45
- 2.4 Justification . . . . . . . . . . . . . . . . . . . . . . . . . 47
- 2.4.1 Comparison between CRAN and Other Communities . . . . . . . 48
- 2.4.2 Nuclear Safety Analysis Software Case Study . . . . . . . . . 49
- 2.5 Concluding Remarks . . . . . . . . . . . . . . . . . . . . . . 50

## 3 Making Scientific Software Easier to Understand, Test, and Communicate through Software Engineering . . . . . . . . . . . . . . . . . . . . 53

Matthew Patrick

- 3.1 Introduction . . . . . . . . . . . . . . . . . . . . . . . . . . 54
- 3.2 Case Studies . . . . . . . . . . . . . . . . . . . . . . . . . 56
- 3.3 Challenges Faced by the Case Studies . . . . . . . . . . . . . . 56
- 3.3.1 Intuitive Testing . . . . . . . . . . . . . . . . . . . . . . 60
- 3.3.2 Automating Tests . . . . . . . . . . . . . . . . 62
- 3.3.3 Legacy Code . . . . . . . . . . . . . . . . . . . . . . . . 64
- 3.3.4 Summary . . . . . . . . . . . . . . . . . . . . . . . . . . 66
- 3.4 Iterative Hypothesis Testing . . . . . . . . . . . . . . . . . . 66
- 3.4.1 The Basic SEIR Model . . . . . . . . . . . . . . . . . . . . 67
- 3.4.2 Experimental Methodology . . . . . . . . . . . . . . . . . . 68
- 3.4.3 Initial Hypotheses . . . . . . . . . . . . . . . . . . . . . 69
- 3.4.3.1 Sanity Checks . . . . . . . . . . . . . . . . . . . . . . 69
- 3.4.3.2 Metaphoric Relations . . . . . . . . . . . . . . . . . . . 70
- 3.4.3.3 Mathematical Derivations . . . . . . . . . . . . . . . . . 71
- 3.4.4 Exploring and Refining the Hypotheses . . . . . . . . . . . . 71
- 3.4.4.1 Complexities of the Model . . . . . . . . . . . . . . . . 72
- 3.4.4.2 Complexities of the Implementation . . . . . . . . . . . . 73
- 3.4.4.3 Issues Related to Numerical Precision . . . . . . . . . . . 74
