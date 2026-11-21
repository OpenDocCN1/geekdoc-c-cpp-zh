
## SECOND EDITION

## MULTICORE AND GPU PROGRAMMING

### An Integrated Approach

Gerassimos Barlas

![](img/3bb2d26f75394d1c5a3c31f11b290faf_0_0.png)

## Multicore and GPU Programming

## Multicore and GPU Programming

### An Integrated Approach

### Second Edition

Gerassimos Barlas

Morgan Kaufmann is an imprint of Elsevier
50 Hampshire Street, 5th Floor, Cambridge, MA 02139, United States

Copyright © 2023 Elsevier Inc. All rights reserved.

No part of this publication may be reproduced or transmitted in any form or by any means, electronic or mechanical, including photocopying, recording, or any information storage and retrieval system, without permission in writing from the publisher. Details on how to seek permission, further information about the Publisher's permissions policies and our arrangements with organizations such as the Copyright Clearance Center and the Copyright Licensing Agency, can be found at our website: www.elsevier.com/permissions.

This book and the individual contributions contained in it are protected under copyright by the Publisher (other than as may be noted herein).

## Notices

Knowledge and best practice in this field are constantly changing. As new research and experience broaden our understanding, changes in research methods, professional practices, or medical treatment may become necessary.

Practitioners and researchers must always rely on their own experience and knowledge in evaluating and using any information, methods, compounds, or experiments described herein. In using such information or methods they should be mindful of their own safety and the safety of others, including parties for whom they have a professional responsibility.

To the fullest extent of the law, neither the Publisher nor the authors, contributors, or editors, assume any liability for any injury and/or damage to persons or property as a matter of products liability, negligence or otherwise, or from any use or operation of any methods, products, instructions, or ideas contained in the material herein.

## Library of Congress Cataloging-in-Publication Data

A catalog record for this book is available from the Library of Congress

## British Library Cataloguing-in-Publication Data

A catalog record for this book is available from the British Library

ISBN: 978-0-12-814210-5

For information on all Morgan Kaufmann publications visit our website at https://www.elsevier.com/books-and-journals

- Publisher: Stephen Merken
- Editorial Project Manager: Angie Brecken
- Production Project Manager: Karthiyekan Murthy/Manikandan Chandrasekaran
- Designer: Miles Hitchen
- Typeset by VTeX
- Printed in the United States of America
- Last digit is the print number:
- 9 8 7 6 5 4 3 2 1

![](img/3bb2d26f75394d1c5a3c31f11b290faf_4_0.png)

Dedicated to my late parents, Dimitris and Maria,
for making it possible,
and my loving wife Katerina and my two sons
Alexandros and Dimitris, for making it worthwhile.

## Contents

- List of tables ... xv
- Preface ... xvii

## PART 1 Introduction

### CHAPTER 1 Introduction ... 3

- 1.1 The era of multicore machines ... 3
- 1.2 A taxonomy of parallel machines ... 5
- 1.3 A glimpse of influential computing machines ... 7
- 1.3.1 The Cell BE processor ... 8
- 1.3.2 Nvidia's Ampere ... 9
- 1.3.3 Multicore to many-core: TILERA's TILE-Gx8072 and Intel's Xeon Phi ... 12
- 1.3.4 AMD's Epyc Rome: scaling up with smaller chips ... 14
- 1.3.5 Fujitsu A64FX: compute and memory integration ... 16
- 1.4 Performance metrics ... 17
- 1.5 Predicting and measuring parallel program performance ... 21
- 1.5.1 Amdahl's law ... 25
- 1.5.2 Gustafson–Barsis' rebuttal ... 27
- Exercises ... 28

### CHAPTER 2 Multicore and parallel program design ... 31

- 2.1 Introduction ... 31
- 2.2 The PCAM methodology ... 32
- 2.3 Decomposition patterns ... 36
- 2.3.1 Task parallelism ... 37
- 2.3.2 Divide-and-conquer decomposition ... 37
- 2.3.3 Geometric decomposition ... 40
- 2.3.4 Recursive data decomposition ... 43
- 2.3.5 Pipeline decomposition ... 49
- 2.3.6 Event-based coordination decomposition ... 53
- 2.4 Program structure patterns ... 54
- 2.4.1 Single program, multiple data ... 54
- 2.4.2 Multiple program, multiple data ... 55
- 2.4.3 Master–worker ... 56
- 2.4.4 Map–reduce ... 57
- 2.4.5 Fork/join ... 58
- 2.4.6 Loop parallelism ... 60
- 2.5 Matching decomposition patterns with program structure ... 60
- Exercises ... 61

## PART 2 Programming with threads and processes

### CHAPTER 3 Threads and concurrency in standard C++ ... 65

- 3.1 Introduction ... 65
- 3.2 Threads ... 68
- 3.2.1 What is a thread? ... 68
- 3.2.2 What are threads good for? ... 68
- 3.3 Thread creation and initialization ... 69
- 3.4 Sharing data between threads ... 77
- 3.5 Design concerns ... 80
- 3.6 Semaphores ... 82
- 3.7 Applying semaphores in classical problems ... 87
- 3.7.1 Producers-consumers ... 89
- 3.7.2 Dealing with termination ... 93
- 3.7.3 The barbershop problem — introducing fairness ... 105
- 3.7.4 Readers—writers ... 111
- 3.8 Atomic data types ... 117
- 3.8.1 Memory ordering ... 122
- 3.9 Monitors ... 126
- 3.9.1 Design approach #1: critical section inside the monitor ... 131
- 3.9.2 Design approach #2: monitor controls entry to critical section ... 132
- 3.9.3 General semaphores revisited ... 136
- 3.10 Applying monitors in classical problems ... 138
- 3.10.1 Producers-consumers revisited ... 138
- 3.10.2 Readers—writers ... 145
- 3.11 Asynchronous threads ... 152
- 3.12 Dynamic vs. static thread management ... 156
- 3.13 Threads and fibers ... 165
- 3.14 Debugging multi-threaded applications ... 172
- Exercises ... 177

### CHAPTER 4 Parallel data structures ... 181

- 4.1 Introduction ... 181
- 4.2 Lock-based structures ... 185
- 4.2.1 Queues ... 185
- 4.2.2 Lists ... 189
- 4.3 Lock-free structures ... 203
- 4.3.1 Lock-free stacks ... 204
- 4.3.2 A bounded lock-free queue: first attempt ... 209
- 4.3.3 The ABA problem ... 216
