
## Sequential Decision Analytics and Modeling

### Modeling with Python

Warren B. Powell

## Sequential Decision Analytics and Modeling: Modeling with Python

## Other titles in Foundations and Trends® in Technology, Information and Operations Management

- *Service Industrialization, Employment and Wages in the US Information Economy*
  Hiranya Nath, Uday Apte and Uday Karmarkar
  ISBN: 978-1-68083-694-3

- *Worker Productivity in Operations Management*
  Diwas KC
  ISBN: 978-1-68083-666-0

- *Cultural Research in the Production and Operations Management Field*
  Richard Metters, Donna Marshall and Mark Pagell
  ISBN: 978-1-68083-608-0

## Sequential Decision Analytics and Modeling: Modeling with Python

Warren B. Powell
Professor Emeritus
Princeton University
wbpowell328@gmail.com

![](img/4c0f1bad8f5d44e1057ed6e494f9120f_3_0.png)

## Foundations and Trends® in Technology, Information and Operations Management

Published, sold and distributed by:
now Publishers Inc.
PO Box 1024
Hanover, MA 02339
United States
Tel. +1-781-985-4510
www.nowpublishers.com
sales@nowpublishers.com

Outside North America:
now Publishers Inc.
PO Box 179
2600 AD Delft
The Netherlands
Tel. +31-6-51115274

The preferred citation for this publication is
W. B. Powell. Sequential Decision Analytics and Modeling: Modeling with Python. Foundations and Trends® in Technology, Information and Operations Management, vol. 15, no. 4, vol. 16, no. 1-2, pp. 1-307, 2022.

ISBN: 978-1-63828-083-5

© 2022 W. B. Powell

All rights reserved. No part of this publication may be reproduced, stored in a retrieval system, or transmitted in any form or by any means, mechanical, photocopying, recording or otherwise, without prior permission of the publishers.
Photocopying. In the USA: This journal is registered at the Copyright Clearance Center, Inc., 222 Rosewood Drive, Danvers, MA 01923. Authorization to photocopy items for internal or personal use, or the internal or personal use of specific clients, is granted by now Publishers Inc. for users registered with the Copyright Clearance Center (CCC). The services for users can be found on the internet at: www.copyright.com
For those organizations that have been granted a photocopy license, a separate system of payment has been arranged. Authorization does not extend to other kinds of copying, such as that for general distribution, for advertising or promotional purposes, for creating new collective works, or for resale. In the rest of the world: Permission to photocopy must be obtained from the copyright owner. Please apply to now Publishers Inc., PO Box 1024, Hanover, MA 02339, USA; Tel. +1 781 871 0245; www.nowpublishers.com; sales@nowpublishers.com
now Publishers Inc. has an exclusive license to publish this material worldwide. Permission to use this content must be obtained from the copyright license holder. Please apply to now Publishers, PO Box 179, 2600 AD Delft, The Netherlands, www.nowpublishers.com; e-mail: sales@nowpublishers.com

## Contents

### Preface .................................................................... 2

### 1 Modeling Sequential Decision Problems ................................ 4

- 1.1 Getting started .................................................... 6
- 1.2 The modeling process ............................................... 10
- 1.3 Some inventory problems ............................................ 17
- 1.4 The mathematical modeling framework .............................. 27
- 1.5 Modeling uncertainty ............................................... 33
- 1.6 Designing policies ................................................. 36
- 1.7 Next steps ......................................................... 40
- 1.8 What did we learn? ................................................. 42
- 1.9 Exercises .......................................................... 42

### 2 An Asset Selling Problem ............................................. 44

- 2.1 Narrative .......................................................... 44
- 2.2 Basic model ........................................................ 44
- 2.3 Modeling uncertainty ............................................... 49
- 2.4 Designing policies ................................................. 50
- 2.5 Policy evaluation .................................................. 52
- 2.6 Extensions ......................................................... 54
- 2.7 What did we learn? ................................................. 57
- 2.8 Exercises .......................................................... 58

### 3 Adaptive Market Planning .................................................... 64

- 3.1 Narrative .................................................................... 64
- 3.2 Basic model .................................................................. 67
- 3.3 Uncertainty modeling ....................................................... 69
- 3.4 Designing policies ......................................................... 70
- 3.5 Extensions ................................................................... 72
- 3.6 What did we learn? ......................................................... 73
- 3.7 Exercises ...................................................................... 74

### 4 Learning the Best Diabetes Medication .................................... 84

- 4.1 Narrative ...................................................................... 84
- 4.2 Basic model .................................................................... 85
- 4.3 Modeling uncertainty ....................................................... 89
- 4.4 Designing policies ......................................................... 90
- 4.5 Policy evaluation .......................................................... 92
- 4.6 Extensions ................................................................... 93
- 4.7 What did we learn? ......................................................... 94
- 4.8 Exercises ...................................................................... 95

### 5 Stochastic Shortest Path Problems - Static ............................. 102

- 5.1 Narrative ...................................................................... 104
- 5.2 Basic model .................................................................... 104
- 5.3 Modeling uncertainty ....................................................... 107
- 5.4 Designing policies ......................................................... 108
- 5.5 Policy evaluation .......................................................... 108
- 5.6 Extension - Adaptive stochastic shortest paths ....................... 109
- 5.7 What did we learn? ......................................................... 117
- 5.8 Exercises ...................................................................... 118

### 6 Stochastic Shortest Path Problems - Dynamic ............................ 122

- 6.1 Narrative ...................................................................... 122
- 6.2 Basic model .................................................................... 123
- 6.3 Modeling uncertainty ....................................................... 125
- 6.4 Designing policies ......................................................... 126
- 6.5 What did we learn? ......................................................... 130
- 6.6 Exercises ...................................................................... 130

### 7 Applications, Revisited . . . . . . . . . . . . . . . . . . . . 133

- 7.1 The four classes of policies . . . . . . . . . . . . . . . . . . 134
- 7.2 Models, revisited . . . . . . . . . . . . . . . . . . . . . . . 140
- 7.3 On the suboptimality of direct lookahead policies . . . . . . . 151
- 7.4 Online vs. offline objectives . . . . . . . . . . . . . . . . . 154
- 7.5 Derivative-based policy search . . . . . . . . . . . . . . . . 159
- 7.6 Derivative-free policy search . . . . . . . . . . . . . . . . . 161
- 7.7 What did we learn? . . . . . . . . . . . . . . . . . . . . . . 167
- 7.8 Exercises . . . . . . . . . . . . . . . . . . . . . . . . . . . 168

### 8 Energy Storage I . . . . . . . . . . . . . . . . . . . . . . . . 171

- 8.1 Narrative . . . . . . . . . . . . . . . . . . . . . . . . . . . 171
- 8.2 Basic model . . . . . . . . . . . . . . . . . . . . . . . . . 174
- 8.3 Modeling uncertainty . . . . . . . . . . . . . . . . . . . . . 177
- 8.4 Designing policies . . . . . . . . . . . . . . . . . . . . . . 182
- 8.5 What did we learn? . . . . . . . . . . . . . . . . . . . . . . 191
- 8.6 Exercises . . . . . . . . . . . . . . . . . . . . . . . . . . . 192

### 9 Energy Storage II . . . . . . . . . . . . . . . . . . . . . . . 197

- 9.1 Narrative . . . . . . . . . . . . . . . . . . . . . . . . . . . 197
- 9.2 Basic model . . . . . . . . . . . . . . . . . . . . . . . . . 199
- 9.3 Modeling uncertainty . . . . . . . . . . . . . . . . . . . . . 203
- 9.4 Designing policies . . . . . . . . . . . . . . . . . . . . . . 208
- 9.5 What did we learn? . . . . . . . . . . . . . . . . . . . . . . 212
- 9.6 Exercises . . . . . . . . . . . . . . . . . . . . . . . . . . . 212

### 10 Supply Chain Management I: The Two-agent Newsvendor Problem . . . . . . . . . . . . . . . . . . . . 214

- 10.1 Narrative . . . . . . . . . . . . . . . . . . . . . . . . . . . 214
- 10.2 Basic model . . . . . . . . . . . . . . . . . . . . . . . . . 215
- 10.3 Modeling uncertainty . . . . . . . . . . . . . . . . . . . . . 219
- 10.4 Designing policies . . . . . . . . . . . . . . . . . . . . . . 220
- 10.5 What did we learn? . . . . . . . . . . . . . . . . . . . . . . 222
- 10.6 Exercises . . . . . . . . . . . . . . . . . . . . . . . . . . . 223
