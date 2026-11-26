
## REAL-TIME RENDERING

## FOURTH EDITION

- Tomas Akenine-Möller
- Eric Haines
- Naty Hoffman
- Angelo Pesce
- Michał Iwanicki
- Sébastien Hillaire

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_0_0.png)

CPD CERTIFIED
The CPD Certification Service

CRC Press
Taylor & Francis Group
AN A K PETERS BOOK

## Real-Time Rendering

## Fourth Edition

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_2_0.png)

Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## Real-Time Rendering
Fourth Edition

- Tomas Akenine-Möller
- Eric Haines
- Naty Hoffman
- Angelo Pesce
- Michał Iwanicki
- Sébastien Hillaire

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_3_0.png)

CRC Press
Taylor & Francis Group
Boca Raton London New York

CRC Press is an imprint of the Taylor & Francis Group, an Informa business

AN A K PETERS BOOK

CRC Press  
Taylor & Francis Group  
6000 Broken Sound Parkway NW, Suite 300  
Boca Raton, FL 33487-2742

© 2018 by Taylor & Francis Group, LLC  
CRC Press is an imprint of Taylor & Francis Group, an Informa business

No claim to original U.S. Government works

Printed on acid-free paper

International Standard Book Number-13: 978-1-1386-2700-0 (Hardback)

This book contains information obtained from authentic and highly regarded sources. Reasonable efforts have been made to publish reliable data and information, but the author and publisher cannot assume responsibility for the validity of all materials or the consequences of their use. The authors and publishers have attempted to trace the copyright holders of all material reproduced in this publication and apologize to copyright holders if permission to publish in this form has not been obtained. If any copyright material has not been acknowledged please write and let us know so we may rectify in any future reprint.

Except as permitted under U.S. Copyright Law, no part of this book may be reprinted, reproduced, transmitted, or utilized in any form by any electronic, mechanical, or other means, now known or hereafter invented, including photocopying, microfilming, and recording, or in any information storage or retrieval system, without written permission from the publishers.

For permission to photocopy or use material electronically from this work, please access [www.copyright.com](http://www.copyright.com/) or contact the Copyright Clearance Center, Inc. (CCC), 222 Rosewood Drive, Danvers, MA 01923, 978-750-8400. CCC is a not-for-profit organization that provides licenses and registration for a variety of users. For organizations that have been granted a photocopy license by the CCC, a separate system of payment has been arranged.

**Trademark Notice:** Product or corporate names may be trademarks or registered trademarks, and are used only for identification and explanation without intent to infringe.

| Library of Congress Cataloging-in-Publication Data |
|---|
| Names: Möller, Tomas, 1971- author. |
| Title: Real-time rendering / Tomas Akenine-Möller, Eric Haines, Naty Hoffman, Angelo Pesce, Michał Iwanicki, Sébastien Hillaire |
| Description: Fourth edition. | Boca Raton : Taylor & Francis, CRC Press, 2018. |
| Identifiers: LCCN 2018009546 | ISBN 9781138627000 (hardback : alk. paper) |
| Subjects: LCSH: Computer graphics. | Real-time data processing. | Rendering (Computer graphics) |
| Classification: LCC T385 .M635 2018 | DDC 006.6/773—dc23 |
| LC record available at [https://lccn.loc.gov/2018009546](https://lccn.loc.gov/2018009546) |

**Visit the Taylor & Francis Web site at**  
[http://www.taylorandfrancis.com](http://www.taylorandfrancis.com)

**and the CRC Press Web site at**  
[http://www.crcpress.com](http://www.crcpress.com)

Dedicated to Eva, Felix, and Elina
T. A-M.

Dedicated to Cathy, Ryan, and Evan
E. H.

Dedicated to Dorit, Karen, and Daniel
N. H.

Dedicated to Fei, Clelia, and Alberto
A. P.

Dedicated to Aneta and Weronika
M. I.

Dedicated to Stéphanie and Svea
S. H.

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_6_0.png)

Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## Contents

- Preface .................................................... xiii

- 1 Introduction .................................................... 1
- 1.1 Contents Overview .................................................... 3
- 1.2 Notation and Definitions .................................................... 5

- 2 The Graphics Rendering Pipeline .................................................... 11
- 2.1 Architecture .................................................... 12
- 2.2 The Application Stage .................................................... 13
- 2.3 Geometry Processing .................................................... 14
- 2.4 Rasterization .................................................... 21
- 2.5 Pixel Processing .................................................... 22
- 2.6 Through the Pipeline .................................................... 25

- 3 The Graphics Processing Unit .................................................... 29
- 3.1 Data-Parallel Architectures .................................................... 30
- 3.2 GPU Pipeline Overview .................................................... 34
- 3.3 The Programmable Shader Stage .................................................... 35
- 3.4 The Evolution of Programmable Shading and APIs .................................................... 37
- 3.5 The Vertex Shader .................................................... 42
- 3.6 The Tessellation Stage .................................................... 44
- 3.7 The Geometry Shader .................................................... 47
- 3.8 The Pixel Shader .................................................... 49
- 3.9 The Merging Stage .................................................... 53
- 3.10 The Compute Shader .................................................... 54

- 4 Transforms .................................................... 57
- 4.1 Basic Transforms .................................................... 58
- 4.2 Special Matrix Transforms and Operations .................................................... 70
- 4.3 Quaternions .................................................... 76
- 4.4 Vertex Blending .................................................... 84
- 4.5 Morphing .................................................... 87
- 4.6 Geometry Cache Playback .................................................... 92
- 4.7 Projections .................................................... 92

## 5 Shading Basics .................................................... 103

- 5.1 Shading Models ................................................... 103

- 5.2 Light Sources .................................................... 106

- 5.3 Implementing Shading Models ................................... 117

- 5.4 Aliasing and Antialiasing ...................................... 130

- 5.5 Transparency, Alpha, and Compositing ........................ 148

- 5.6 Display Encoding ............................................... 160

## 6 Texturing .......................................................... 167

- 6.1 The Texturing Pipeline ......................................... 169

- 6.2 Image Texturing ................................................ 176

- 6.3 Procedural Texturing ........................................... 198

- 6.4 Texture Animation .............................................. 200

- 6.5 Material Mapping ............................................... 201

- 6.6 Alpha Mapping .................................................. 202

- 6.7 Bump Mapping ................................................... 208

- 6.8 Parallax Mapping ............................................... 214

- 6.9 Textured Lights ................................................ 221

## 7 Shadows ............................................................ 223

- 7.1 Planar Shadows ................................................. 225

- 7.2 Shadows on Curved Surfaces ................................... 229

- 7.3 Shadow Volumes ................................................. 230

- 7.4 Shadow Maps .................................................... 234

- 7.5 Percentage-Closer Filtering .................................. 247

- 7.6 Percentage-Closer Soft Shadows ............................... 250

- 7.7 Filtered Shadow Maps ........................................... 252

- 7.8 Volumetric Shadow Techniques ................................. 257

- 7.9 Irregular Z-Buffer Shadows ................................... 259

- 7.10 Other Applications ............................................ 262

## 8 Light and Color .................................................... 267

- 8.1 Light Quantities ............................................... 267

- 8.2 Scene to Screen ................................................ 281

## 9 Physically Based Shading ......................................... 293

- 9.1 Physics of Light ............................................... 293

- 9.2 The Camera ..................................................... 307

- 9.3 The BRDF ....................................................... 308

- 9.4 Illumination ................................................... 315

- 9.5 Fresnel Reflectance ............................................ 316

- 9.6 Microgeometry .................................................. 327

- 9.7 Microfacet Theory .............................................. 331
