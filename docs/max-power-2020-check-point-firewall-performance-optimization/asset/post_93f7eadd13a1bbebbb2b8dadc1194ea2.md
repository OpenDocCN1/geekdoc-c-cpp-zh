
## MAX POWER 2020

## CHECK POINT FIREWALL PERFORMANCE OPTIMIZATION

- THIRD EDITION -

Foreword by Dameon D. Welch-Abernathy a.k.a. PhoneBoy

## Timothy C. Hall

Third Edition

ISBN: 9781652347705

Copyright © 2020 by Shadow Peak Inc. All rights reserved.

The author has taken care in the preparation of this book, but makes no expressed or implied warranty of any kind and assumes no responsibility for errors or omissions. No liability is assumed for incidental or consequential damages in connection with or arising out of the use of the information or commands contained herein. In no event will author be liable to you for damages, including any loss of profits, lost savings, or other incidental or consequential damages arising out of the book or its contents. This book is sold AS IS and without warranty. You should always use reasonable care, including backup and other appropriate precautions when working with computers, networks, network devices and files.

No part of this publication may be reproduced, distributed, or transmitted in any form or by any means, including photocopying, recording, or other electronic or mechanical methods, without the prior written permission of the publisher, except in the case of brief quotations embodied in critical reviews and certain other noncommercial uses permitted by copyright law. For permission requests for use of material from this work, or to notify us concerning piracy of this work, please contact: Shadow Peak Inc. maxpower@shadowpeak.com

Certain information in this book is the protected Copyright of Check Point Software Technologies Ltd. All rights reserved. Product names, technologies and various Check Point designations are trademarks of Check Point (R) Software Technologies Ltd. Use permission was granted for this book. No further use is permitted.

Cover Images provided by iStock

## Table of Contents

- List of Figures....................................................................xiii
- List of Tables....................................................................xix
- Foreword........................................................................xxi
- Preface...........................................................................xxiii
  - Why Was This Book Created?........................................xxiii
  - Third Edition Notes....................................................xxiv
  - How to Use This Book...............................................xxv
  - Conventions.............................................................xxvi
  - And Now for a Word................................................xxvii
  - About the Author....................................................xxviii
- Acknowledgments............................................................xxix
- Chapter 1 R80.30 Introduction & Concepts...........................31
  - Introduction..............................................................31
  - Background: Check Point History & Architecture............32
  - Gaia 3.10 Kernel Update............................................33
  - Tip: Making Gaia Kernel Variable Adjustments..............33
  - Your Best Friend: GA Jumbo Hotfix Accumulators...........34
  - Methodology............................................................36
  - Latency vs. Loss......................................................36
  - Useful Performance-Related CheckMates Community Tools...37
  - The "Super Seven" Performance Assessment Commands......37
  - Common Check Point Commands (ccc)..........................38
- Useful Performance-Related Tools Provided by Check Point....38
  - healthcheck.sh........................................................38
  - cpsizeme................................................................41
  - cpview....................................................................41
  - fw monitor & cppcap..............................................41
- Check Point Performance Test Results: 5600 Model........................................42
- Performance Testing Environment Setup....................................................43
- Discovery............................................................................................44
- Network Device Health Check....................................................................48
- Monitoring Blade Present?........................................................................49
- Determining the Busiest Times of Day........................................................52
- R80.30 Introduction & Concepts: Key Points..................................................55
- Chapter 2 Layers 1&2 Performance Optimization............................................57
  - Background............................................................................................57
  - Discovery............................................................................................58
  - Preferred NIC Hardware: Intel & Mellanox....................................................60
  - Don't Do It: Broadcom & Emulex NICs..........................................................61
  - Mellanox NIC Firmware Updates....................................................................62
  - Watch Out: Non-standard Firewall Interface MTUs..........................................62
  - Cisco Nexus Interoperability Tips................................................................63
  - NIC Card Slot Location & Performance..........................................................64
  - A Millisecond in the Life of a Frame............................................................65
  - The RX "Dark Triad"................................................................................67
  - Network Interface Stability and Error Counters..............................................69
  - Mitigating Overruns (RX-OVR): Interface Bonding vs. Flow Control....................69
  - Interface Bonding with 802.3ad..................................................................70
  - Special Case: RX-OVR and RX-DRP Increment in Lockstep..................................73
  - Beware: Ethernet Flow Control Mechanism (Pause Frames)................................73
  - Other Network Interface Errors: RX-ERR......................................................75
  - What about RX-DRP?................................................................................77
  - Increasingly Rare but Still Deadly: Duplex Mismatches....................................77
  - A Tale of Two Duplexes............................................................................80
  - Firewall Hardware Health Check..................................................................81
  - Firewall Open Hardware BIOS Tuning............................................................83
  - Spanning Tree Protocol (STP) Sanity Check....................................................84
  - Layers 1&2 Performance Optimization: Key Points............................................90
- Chapter 3 Layer 3 Performance Optimization.....91
  - Background.....91
  - Discovery & Analysis.....91
  - The Dual Default Gateway Problem.....92
  - Asymmetric Path Issue.....96
  - ICMP Redirect Issue.....100
  - Special Case: Mismatched Subnet Masks in the Same IP Subnet.....103
  - Core Router Supernet Loops.....103
  - ICMP: Canary in the Coal Mine.....105
  - ARP Neighbor Table Overflows.....106
  - Layer 3 Performance Optimization: Key Points.....110
- Chapter 4 Basic Gaia 3.10 Optimization.....111
  - Background.....111
  - Gaia 3.10 Kernel Update.....112
  - Introduction: User Space Firewall (USFW).....112
  - USFW: Discovery.....113
  - Software Blades Performance Impact.....114
  - The “top” & “free” Gaia/Linux Commands.....117
  - Top Output: “us” – Process Space.....117
  - Top Output: “sy” & “si” – System Space.....121
  - Top Output: “wa” – Waiting for I/O Operation.....122
  - Top Output: “hi” & “st” – HW Interrupts & “Stolen” CPU Cycles.....122
  - Gaia Memory Management.....123
  - Firewall Disk Space Check.....124
  - Solid State Drive (SSD) Considerations.....125
  - Check Point Specific Commands.....126
  - Memory Allocation Failures.....126
  - Connection Table Overflows.....129
  - Gaia OS Monitoring with cpview.....133
  - The sar Command.....139
  - More Granularity Needed? Using top in Batch Mode.....141
  - Basic Gaia 3.10 Optimization: Key Points.....144
