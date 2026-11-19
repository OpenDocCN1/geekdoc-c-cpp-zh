
# SECOND EDITION
# INTRODUCTION TO CHEMICAL ENGINEERING ANALYSIS USING MATHEMATICA
# FOR CHEMISTS, BIOTECHNOLOGISTS AND MATERIALS SCIENTISTS

HENRY C. FOLEY

![](img/569f825c09fd7a09537e25a7bcf35cf2_0_0.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_0_1.png)

# *For Karin*

# Introduction to Chemical Engineering Analysis Using Mathematica

# For Chemists, Biotechnologists and Materials Scientists

Second Edition

Henry C. Foley
New York Institute of Technology
New York, NY, United States

![](img/569f825c09fd7a09537e25a7bcf35cf2_3_0.png)

Academic Press is an imprint of Elsevier
125 London Wall, London EC2Y 5AS, United Kingdom
525 B Street, Suite 1900, San Diego, CA 92101, United States
50 Hampshire Street, 5th Floor, Cambridge, MA 02139, United States
The Boulevard, Langford Lane, Kidlington, Oxford OX5 1GB, United Kingdom
Copyright © 2021 Elsevier Inc. All rights reserved.

No part of this publication may be reproduced or transmitted in any form or by any means, electronic or mechanical, including photocopying, recording, or any information storage and retrieval system, without permission in writing from the publisher. Details on how to seek permission, further information about the Publisher's permissions policies and our arrangements with organizations such as the Copyright Clearance Center and the Copyright Licensing Agency, can be found at our website: www.elsevier.com/permissions.

This book and the individual contributions contained in it are protected under copyright by the Publisher (other than as may be noted herein).

# Notices

Knowledge and best practice in this field are constantly changing. As new research and experience broaden our understanding, changes in research methods, professional practices, or medical treatment may become necessary.

Practitioners and researchers must always rely on their own experience and knowledge in evaluating and using any information, methods, compounds, or experiments described herein. In using such information or methods they should be mindful of their own safety and the safety of others, including parties for whom they have a professional responsibility.

To the fullest extent of the law, neither the Publisher nor the authors, contributors, or editors, assume any liability for any injury and/or damage to persons or property as a matter of products liability, negligence or otherwise, or from any use or operation of any methods, products, instructions, or ideas contained in the material herein.

# Library of Congress Cataloging-in-Publication Data

A catalogue record for this book is available from the Library of Congress

# British Library Cataloging-in-Publication Data

A catalogue record for this book is available from the British Library

ISBN: 978-0-12-820001-3

For information on all Academic Press publications visit our website at https://www.elsevier.com/books-and-journals

Publisher: Susan Dennis
Acquisitions Editor: Anita A. Koch
Editorial Project Manager: Liz Heijkoop
Production Project Manager: Bharatwaj Varatharajan
Designer: Mark Rogers
Typeset by VTeX

![](img/569f825c09fd7a09537e25a7bcf35cf2_4_0.png)

## Contents

- **Introduction** ........................ ix
- A bit of an explanation of this book ........................ ix
- Chapter subjects in brief ........................ xi
- Conclusion ........................ xx

- **Chapter 1: A primer of Mathematica** ........................ 1
- Getting started in Mathematica ........................ 1
- Basics ........................ 1
- Equals (==), equal equals (===), and colon equals (:=) ........................ 2
- Simple commands ........................ 12
- Table ........................ 14
- Do ........................ 23
- Plot, Plot3D, and ContourPlot ........................ 26
- Module ........................ 33
- ListPlot, Fit, and Show ........................ 49
- DSolve ........................ 81
- NDSolve ........................ 93
- NonlinearModelFit ........................ 98
- Point: another versatile graphics method ........................ 107
- Conclusion ........................ 129

- **Chapter 2: Elementary single component systems** ........................ 131
- The conservation of mass principle, the concept of a control volume ........................ 131
- Filling a vessel with a pelleted solid: conservation of mass ........................ 136
- Pressurizing an initially evacuated tank with an ideal gas ........................ 153
- Filling a cylindrical tank ........................ 158
- Time dependent flows ........................ 162
- Geometry and the left-hand side of the mass balance equation ........................ 167
- The triangular trough ........................ 167
- The conical tank ........................ 175
- The semi-cylindrical trough ........................ 179
- The spherical tank ........................ 191
- Depositing a polymer coating on a disk ........................ 192

- Conclusion .................................................................... 200

# Chapter 3: The draining tank and related systems .................... 201

- The right-hand side of the mass balance equation .................... 201
- Mechanism of water flow from a tank: Torricelli's law - a constitutive relationship .................... 202
- Experiment and the constitutive equation .................... 203
- Solving for level as a function of time .................... 212
- Mass input, output, and control .................... 214
- Control .................... 223
- Conclusion .................... 232

# Chapter 4: Multiple component systems .................... 233

- The concept of the component balance .................... 233
- Concentration versus density .................... 234
- The well-mixed system .................... 235
- Multicomponent systems .................... 236
- Liquid and an insoluble solid .................... 236
- Liquid and soluble solid .................... 247
- Density as a function of concentration .................... 261
- Washing a salt solution from a vessel .................... 271
- The pulse input tracer experiment and analysis .................... 277
- Mixing .................... 285
- Conclusion .................... 292

# Chapter 5: Multiple phases - mass transfer .................... 295

- Salt dissolution .................... 296
- Batch Dissolution .................... 298
- Fit to the batch data .................... 304
- Semi-continuous: pseudo-steady state .................... 308
- Full solution .................... 310
- Liquid-liquid system .................... 318
- Fully continuous .................... 318
- Conclusion .................... 355

# Chapter 6: Adsorption and permeation .................... 357

- Adsorption .................... 357
- Semi-continuous adsorption .................... 381
- Continuous adsorption .................... 404
- Plug flow and a simple rate model .................... 425
- Langmuir and plug flow a numerical approach .................... 439
- Permeation .................... 454
- Permeation as adsorption and diffusion ........................ 455
- Expanding cell ............................................ 473
- Conclusion .................................................. 482

# Chapter 7: Reacting species - kinetics and batch reactors ........................ 483

- How chemical reactions take place ........................ 484
- No-flow/batch system ...................................... 488
- Simple irreversible reactions - first to N<sup>th</sup> order ........................ 489
- First order kinetics ...................................... 489
- Second order kinetics overall ............................. 499
- N<sup>th</sup> order ............................................ 506
- Reversible reactions - chemical equilibrium ............... 509
- Complex reactions ......................................... 525
- Series .................................................... 525
- Series-parallel reactions ................................. 539
- High dilution ............................................. 544
- Langmuir-Hinshelwood-Hougen-Watson kinetics (LHHW) ..... 551
- Microbial population dynamics ............................. 569
- Temperature dependence of reaction rates ................. 575
- Conversion and selectivity ................................ 600
- Time required for a specified conversion .................. 605
- Effect of stoichiometry ................................... 609
- Complex reactions and the steady state approximation ...... 612
- Lindemann ................................................. 612
- Rice-Herzfeld ............................................. 620
- Conclusion .................................................. 632

# Chapter 8: Flow reactors .................................... 633

- Introduction to flow reactors ............................. 633
- Semi-continuous systems, fed-batch reactors ............... 633
- Second order kinetics and negligible volume change ........ 651
- Pseudo-steady state analysis in FBR ....................... 675
- Numerical analysis of the fed-batch reactor ............... 678
- Constant volume batch reactor (CVBR) versus the fed-batch reactor (FBR) .... 681
- Accounting for larger volume change ....................... 693
- Economic potential ........................................ 697
- Continuous flow reactors .................................. 712
- Continuous flow stirred tank reactor ...................... 713
- Steady state CSTR with higher order, reversible kinetics .. 718
- Time dependence - the transient approach to steady state and saturation kinetics .................................................. 724
