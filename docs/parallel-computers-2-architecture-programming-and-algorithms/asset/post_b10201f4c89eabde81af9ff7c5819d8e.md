
## HOCKNEY JESSHOPE
## PARALLEL COMPUTERS 2

![](img/e827a1dffa5276576313dc41ef4c7c70_0_0.png)

## Parallel Computers 2

![](img/e827a1dffa5276576313dc41ef4c7c70_2_0.png)

## Taylor & Francis
## Taylor & Francis Group
http://taylorandfrancis.com

## Parallel Computers 2
## ARCHITECTURE, PROGRAMMING AND ALGORITHMS

## R. W. Hockney
Emeritus Professor, University of Reading

## C. R. Jesshope
Reader in Computer Architecture, Department of Electronics and Computer Science, University of Southampton

![](img/e827a1dffa5276576313dc41ef4c7c70_3_0.png)

CRC Press Taylor & Francis Group Boca Raton London New York. CRC Press is an imprint of the Taylor & Francis Group, an informa business.

First published 1988 by IOP Publishing Ltd
First edition (Parallel Computers) 1981
Second edition 1988
Published 2019 by CRC Press
Taylor & Francis Group
6000 Broken Sound Parkway NW, Suite 300
Boca Raton, FL 33487-2742
© 1988 by Taylor & Francis Group, LLC
CRC Press is an imprint of Taylor & Francis Group, an Informa business
No claim to original U.S. Government works
ISBN 13: 978-0-85274-811-4 (hbk)

This book contains information obtained from authentic and highly regarded sources. Reasonable efforts have been made to publish reliable data and information, but the author and publisher cannot assume responsibility for the validity of all materials or the consequences of their use. The authors and publishers have attempted to trace the copyright holders of all material reproduced in this publication and apologize to copyright holders if permission to publish in this form has not been obtained. If any copyright material has not been acknowledged please write and let us know so we may rectify in any future reprint.

Excerpt as permitted under U.S. Copyright Law, no part of this book may be reprinted, reproduced, transmitted, or utilized in any form by any electronic, mechanical, or other means, now known or hereafter invented, including photocopying, microfilming, and recording, or in any information storage or retrieval system, without written permission from the publishers.

For permission to photocopy or use material electronically from this work, please access www.copyright.com (http://www.copyright.com/) or contact the Copyright Clearance Center, Inc. (CCC), 222 Rosewood Drive, Danvers, MA 01923, 978.750.8400. CCC is a not-for-profit organization that provides licenses and registration for a variety of users. For organizations that have been granted a photocopy license by the CCC, a separate system of payment has been arranged.

Trademark Notice: Product or corporate names may be trademarks or registered trademarks, and are used only for identification and explanation without intent to infringe.

Visit the Taylor & Francis Web site at
http://www.taylorandfrancis.com
and the CRC Press Web site at
http://www.crcpress.com

British Library Cataloguing in Publication Data
Hockney, R. W.
Parallel computers 2: architecture, programming and algorithms.—2nd ed.
1. Parallel processing (Electronic computers)
I. Title. II. Jesshope, C. R. III. Hockney, R. W. Parallel computers
004'.35 QA76.6
ISBN 0-85274-811-6
ISBN 0-85274-812-4 (pbk.)

Library of Congress Cataloging in Publication Data
Hockney, Roger W.
Parallel computers.
Bibliography: p.
Includes index.
1. Electronic digital computers. 2. Electronic data processing computers. I. Jesshope, C. R. II. Title
QA76.5H57 1988 004'.35 87-28849
ISBN 0-85274-811-6
ISBN 0-85274-812-4 (pbk.)

Typeset by P & R Typesetters Ltd

## To our wives, Judith and Susie

![](img/e827a1dffa5276576313dc41ef4c7c70_6_0.png)

## Taylor & Francis
## Taylor & Francis Group
http://taylorandfrancis.com

## Contents

## PREFACE

## 1 INTRODUCTION 1
- 1.1 History of parallelism and supercomputing 2
- 1.2 Classification of designs 53
- 1.3 Characterisation of performance 81

## 2 PIPELINED COMPUTERS 117
- 2.1 Selection and comparison 117
- 2.2 The CRAY X-MP and CRAY-2 118
- 2.3 The CDC CYBER 205 and ETA10 155
- 2.4 Japanese vector computers: Fujitsu, Hitachi, NEC 190
- 2.5 The FPS AP-120B, FPS164 (M140, M30), 264 (M60), 164/MAX (M145) 206

## 3 MULTIPROCESSORS AND PROCESSOR ARRAYS 245
- 3.1 The limitations of pipelining 245
- 3.2 The alternative of replication 246
- 3.3 Switching networks 259
- 3.4 An historical perspective: ICL DAP, BSP, HEP 285
- 3.5 Replication—a future with vlsi: AMT DAP, RPA, Transputer 322

## 4 PARALLEL LANGUAGES 370
- 4.1 Introduction 370
- 4.2 Implicit parallelism and vectorisation 375
- 4.3 Structure parallelism: DAP FORTRAN, FORTRAN 8X, CMLISP 383
- 4.4 Process parallelism: OCCAM 418
- 4.5 Techniques for exploiting parallelism 428

## 5 PARALLEL ALGORITHMS 432
- 5.1 General principles 432
- 5.2 Recurrences 448
- 5.3 Matrix multiplication 465
- 5.4 Tridiagonal systems 470
- 5.5 Transforms 489
- 5.6 Partial differential equations 524

## 6 TECHNOLOGY AND THE FUTURE 551
- 6.1 Characterisation 553
- 6.2 Bipolar technologies (TTL, ECL, I2L) 556
- 6.3 MOS technologies (NMOS and CMOS) 557
- 6.4 Scaling technologies 561
- 6.5 The problems with scaling 562
- 6.6 System partitioning 570
- 6.7 Wafer-scale integration 575
- 6.8 The last word 580

## APPENDIX 581
## REFERENCES 587
## INDEX 611

## Preface to the First Edition

The 1980s are likely to be the decade of the parallel computer, and it is the purpose of this book to provide an introduction to the topic. Although many computers have displayed examples of parallel or concurrent operation since the 1950s, it was not until 1974–5 that the first computers appeared that were designed specifically to use parallelism in order to operate efficiently on vectors or arrays of numbers. These computers were based on either executing in parallel the various subfunctions of an arithmetic operation in the same manner as a factory assembly line (pipelined computers such as the CDC STAR and the TIASC), or replicating complete arithmetic units (processor arrays such as the ILLIAC IV). There were many problems in these early designs but by 1980 several major manufacturers were offering parallel computers on a commercial basis, as opposed to the previous research projects. The main examples are the CRAY-1 (actually first installed in 1976) and the CDC CYBER 205 pipelined computers, and the ICL DAP and Burroughs BSP processor arrays. Unfortunately, since we wrote this material Burroughs have experienced problems in the production of the BSP and, although a prototype machine was built, Burroughs have withdrawn from this project. However, this still remains a very interesting design and with its demise perhaps gives more insight into this field. Pipelined designs are also becoming popular as processors to attach to minicomputers for signal processing or the analysis of seismic data, and also as attachments to microprocessor based systems. Examples are the FPS AP-120B, FPS-164, Data General AP/130 and IBM 3838.

Parallelism has been introduced in the above design because improvements in circuit speeds alone cannot produce the required performance. This is evident also in the design studies produced for the proposed National Aeronautics Simulation Facility at NASA Ames. This is to be based on a computer capable of 10^9 floating-point operations per second. The CDC proposal for this machine comprises four high-performance pipelined units, whereas the Burroughs design is an array of 512 replicated arithmetic units. The advent of very large-scale integration (vlsi) as a reliable chip manufacturing process, provides a technology that can produce very large arrays of simple processing elements (pes). The ICL DAP (4096 pes) and the Goodyear Aerospace MPP are early examples of processor arrays that are likely to be developed within the decade to take advantage of vlsi technology. It may be claimed that the above designs are of interest only to large scientific laboratories and are not likely to make an impact on the mass of computer users. Most experience shows, however, that advances in computer architecture first made for the scientific market do later become part of the general computing scene.

It seems therefore that the need for greater parallelism in design (i.e. the demand for greater performance than circuit speed alone can give), coupled with the technology for implementing highly parallel designs (vlsi), is likely to make parallelism in computer architecture a growth area in the 1980s. It is the purpose of this book to explain the principles of and to classify both pipelined and array-like designs, to show how these principles have been actually implemented in a number of successful current designs (the CRAY-1, CYBER 205, FPS AP-120B, ICL DAP and Burroughs BSP), and to compare the performance of the different designs on a number of substantial applications (matrix operations, FFT, Poisson-solving). The advent of highly parallel architectures also introduces the problem of designing numerical algorithms that execute efficiently on them, and computer languages in which these algorithms can be expressed. We regard the algorithmic and language aspects of parallelism as being equally important as the architectural, and devote chapters specifically to them.

A feature of our treatment that may be novel is the concept of a two-parameter description of the performance of a computer: in addition to the usual maximum performance in floating-point operations per second r_inf, we introduce the half-performance length n_1/2, which is the length of vector that is required to achieve half the maximum performance. This variable may also be regarded as measuring the amount of parallelism in a design and varies from n_1/2 = 0 for a serial computer to n_1/2 = infinity for an infinite array of processors. Thus the second parameter nicely classifies parallel designs into a spectrum characterised by a quantitative measure. It therefore answers the question: how parallel is my computer? Of equal importance is the fact that n_1/2 also determines quantitatively the choice of the most efficient algorithm. It therefore also answers the question: what is the best algorithm to use on my parallel computer? We have also introduced an algebraic-style notation, that enables the overall architecture of a computer to be expressed
