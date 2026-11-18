
# Chapman & Hall/CRC Artificial Intelligence and Robotics Series

## INTELLIGENT AUTONOMY OF UAVS

### Advanced Missions and Future Use

Yasmina Bestaoui Sebbane

![](img/adc5c2f065f3bf1dfdf09e95d3792b1c_0_0.png)

![](img/adc5c2f065f3bf1dfdf09e95d3792b1c_0_1.png)

![](img/adc5c2f065f3bf1dfdf09e95d3792b1c_0_2.png)

CPD Certified  
CRC Press  
Taylor & Francis Group  
A CHAPMAN & HALL BOOK  

Series Editor: Roman V. Yampolskiy

- The Virtual Mind  
  Designing the Logic to Approximate Human Thinking  
  Niklas Hageback  

- Artificial Intelligence, Second Edition  
  With an Introduction to Machine Learning  
  Richard E. Neapolitan and Xia Jiang  

- Intelligent Autonomy of UAVs  
  Advanced Missions and Future Use  
  Yasmina Bestaoui Sebbane  

CRC Press  
Taylor & Francis Group  
6000 Broken Sound Parkway NW, Suite 300  
Boca Raton, FL 33487-2742  

© 2018 by Taylor & Francis Group, LLC  
CRC Press is an imprint of Taylor & Francis Group, an Informa business  
No claim to original U.S. Government works  
Printed on acid-free paper  
Version Date: 20180220  

International Standard Book Number-13: 978-1-138-56849-5 (Hardback)  

This book contains information obtained from authentic and highly regarded sources. Reasonable efforts have been made to publish reliable data and information, but the author and publisher cannot assume responsibility for the validity of all materials or the consequences of their use. The authors and publishers have attempted to trace the copyright holders of all material reproduced in this publication and apologize to copyright holders if permission to publish in this form has not been obtained. If any copyright material has not been acknowledged please write and let us know so we may rectify in any future reprint.  

Except as permitted under U.S. Copyright Law, no part of this book may be reprinted, reproduced, transmitted, or utilized in any form by any electronic, mechanical, or other means, now known or hereafter invented, including photocopying, microfilming, and recording, or in any information storage or retrieval system, without written permission from the publishers.  

For permission to photocopy or use material electronically from this work, please access www.copyright.com (http://www.copyright.com/) or contact the Copyright Clearance Center, Inc. (CCC), 222 Rosewood Drive, Danvers, MA 01923, 978-750-8400. CCC is a not-for-profit organization that provides licenses and registration for a variety of users. For organizations that have been granted a photocopy license by the CCC, a separate system of payment has been arranged.  

Trademark Notice: Product or corporate names may be trademarks or registered trademarks, and are used only for identification and explanation without intent to infringe.  

| Library of Congress Cataloging-in-Publication Data | | |
| :--- | :--- | :--- |
| Names: Bautista Sebbane, Yasmina, author. | | |
| Title: Intelligent Autonomy of UAVs : advanced missions and future use / Yasmina Bautista Sebbane. | | |
| Description: Boca Raton, FL : Taylor & Francis Group, 2018. | | |
| Series: Chapman & Hall/CRC artificial intelligence and robotics ; no. 3 | | |
| | "A CRC title, part of the Taylor & Francis imprint, a member of the Taylor & Francis Group, the academic division of T&F Informa plc." | |
| Includes bibliographical references and index. | | |
| Identifiers: LCCN 2017055353 | ISBN 9781138568495 (hardback : acid-free paper) | |
| Subjects: LCSH: Unmanned aerial vehicles. | Automatic pilot. | Aircraft—Guidance systems. |
| LCC TL685.5 .B38 2018 | DDC 629.13/233--dc23 | |
| LC record available at https://lccn.loc.gov/2017055353 | | |

Visit The Taylor & Francis Web site at http://www.taylorandfrancis.com and the CRC Press Web site at http://www.crcpress.com  

*To my family.*  

![](img/adc5c2f065f3bf1dfdf09e95d3792b1c_6_0.png)

# Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com  

## Contents

- Preface ... xiii

- Chapter 1 • Introduction ... 1
  - 1.1 INTRODUCTION ... 1
  - 1.2 USE OF UNMANNED AERIAL SYSTEMS ... 2
    - 1.2.1 Regulations ... 3
      - 1.2.1.1 U.S. regulations ... 4
      - 1.2.1.2 European regulations ... 6
      - 1.2.1.3 U.K. regulations ... 8
    - 1.2.2 Risk analysis ... 9
    - 1.2.3 Financial potential ... 13
    - 1.2.4 Privacy issue ... 14
  - 1.3 UNMANNED AERIAL SYSTEM ... 15
    - 1.3.1 Ground control station ... 17
    - 1.3.2 UAV operator ... 18
      - 1.3.2.1 Training environment ... 19
      - 1.3.2.2 Assistant systems ... 20
    - 1.3.3 UAV simulation ... 21
      - 1.3.3.1 Architecture ... 23
      - 1.3.3.2 Human-UAV interface considerations ... 24
  - 1.4 CASE STUDIES ... 24
    - 1.4.1 Industrial applications ... 26
      - 1.4.1.1 Infrastructure monitoring ... 27
      - 1.4.1.2 Photovoltaic modules monitoring ... 29
    - 1.4.2 Civil engineering ... 30
      - 1.4.2.1 3-D building imaging ... 31
      - 1.4.2.2 Roof insulation inspection ... 32
      - 1.4.2.3 Bridge inspection ... 32
    - 1.4.3 Safety and security 33
      - 1.4.3.1 Traffic monitoring 33
      - 1.4.3.2 Nuclear, biological, and chemical accident 36
      - 1.4.3.3 Landmine detection 36
    - 1.4.4 Environmental applications 37
      - 1.4.4.1 Geo-referencing 38
      - 1.4.4.2 Earth observation and mapping 38
      - 1.4.4.3 Atmospheric monitoring 40
      - 1.4.4.4 Wildlife evaluation 41
    - 1.4.5 Precision agriculture 41
      - 1.4.5.1 Biomass inspection 43
      - 1.4.5.2 Soil monitoring 45
      - 1.4.5.3 Forestry 45
    - 1.4.6 Disaster relief 46
      - 1.4.6.1 Search and rescue 47
      - 1.4.6.2 Fires monitoring 52
    - 1.4.7 Aided communication system 55
  - 1.5 CONCLUSION 56

- Bibliography 57

- Chapter 2 • Mission Framework 69
  - 2.1 INTRODUCTION 69
  - 2.2 AUTONOMY 70
    - 2.2.1 Levels of autonomy 71
    - 2.2.2 Decision making 74
      - 2.2.2.1 Human impact 74
      - 2.2.2.2 Operational autonomy 75
    - 2.2.3 Fundamentals 79
      - 2.2.3.1 Graph theory basics 79
      - 2.2.3.2 Temporal logic 81
      - 2.2.3.3 Sensor coverage 83
  - 2.3 HOMOGENEOUS UAV TEAM 85
    - 2.3.1 Modeling 86
      - 2.3.1.1 SISO systems 86
      - 2.3.1.2 MIMO systems 87
    - 2.3.2 Planning 88
    - 2.3.3 Cooperative path following 94
      - 2.3.3.1 Formation control 94
      - 2.3.3.2 Cooperative mission 95
    - 2.3.4 Communication 97
      - 2.3.4.1 Basics 97
      - 2.3.4.2 Information architectures 99
    - 2.3.5 Task assignment 101
      - 2.3.5.1 Intra-path constraints 101
      - 2.3.5.2 Urban environments 102
  - 2.4 HETEROGENEOUS UAVS TEAM 104
    - 2.4.1 Consensus algorithm 104
    - 2.4.2 Task assignment 105
      - 2.4.2.1 Dynamic resource allocation 105
      - 2.4.2.2 Auction-based approach 105
      - 2.4.2.3 Deadlock problem 106
  - 2.5 UAV-UGV TEAMS 107
    - 2.5.1 Coordination framework 108
    - 2.5.2 Relative localization approach 109
    - 2.5.3 Logistics service stations 110
      - 2.5.3.1 Continuous approximation model 111
      - 2.5.3.2 Interoperable framework 112
  - 2.6 MISSION ANALYSIS 112
    - 2.6.1 Methodology 113
      - 2.6.1.1 Photography with UAV 113
      - 2.6.1.2 Emergency response with UAV 120
    - 2.6.2 Mission specificity 121
      - 2.6.2.1 High-level language 122
      - 2.6.2.2 Model checking of missions 127
    - 2.6.3 Human-UAV Team 129
      - 2.6.3.1 Human-UAV Interaction 130
      - 2.6.3.2 Operator versus UAV 133
  - 2.7 CONCLUSION 136

- Bibliography 137

- CHAPTER 3 • Orienteering and Coverage 147
  - 3.1 INTRODUCTION 147
  - 3.2 OPERATIONAL RESEARCH PRELIMINARIES 147
    - 3.2.1 General vehicle routing problem 148
    - 3.2.2 Traveling salesperson problem 148
      - 3.2.2.1 Deterministic traveling salesperson 150
      - 3.2.2.2 Stochastic traveling salesperson 153
    - 3.2.3 Postperson problem 156
      - 3.2.3.1 Chinese postperson problem 156
      - 3.2.3.2 Rural postperson problem 161
    - 3.2.4 Knapsack problem 165
  - 3.3 ORIENTEERING 167
    - 3.3.1 Orienteering problem formulation 167
      - 3.3.1.1 Nominal orienteering problem 167
      - 3.3.1.2 Robust orienteering problem 169
      - 3.3.1.3 UAV team orienteering problem 171
    - 3.3.3 UAV sensor selection 174
  - 3.4 COVERAGE 177
    - 3.4.1 Barrier coverage 179
      - 3.4.1.1 Barrier coverage approach 180
      - 3.4.1.2 Sensor deployment and coverage 182
    - 3.4.2 Perimeter coverage 183
      - 3.4.2.1 Coverage of a circle 183
      - 3.4.2.2 Dynamic boundary coverage 185
    - 3.4.3 Area coverage 187
      - 3.4.3.1 Preliminaries 187
      - 3.4.3.2 Boustrophedon cellular decomposition 192
      - 3.4.3.3 Spiral path 194
      - 3.4.3.4 Distributed coverage 198
  - 3.5 CONCLUSION 217
  - Bibliography 219

- CHAPTER 4 • Deployment, Patrolling, and Foraging 229
  - 4.1 INTRODUCTION 229
  - 4.2 AERIAL DEPLOYMENT 230
