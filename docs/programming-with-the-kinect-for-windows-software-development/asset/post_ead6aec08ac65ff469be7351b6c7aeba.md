
## Programming with the Kinect for Windows Software Development Kit

![](img/d36cd0f5d8cda00458dcd32b68eceec3_0_0.png)

David Catheu

PUBLISHED BY
Microsoft Press
A Division of Microsoft Corporation
One Microsoft Way
Redmond, Washington 98052-6399
Copyright © 2012 by David Catheuse
All rights reserved. No part of the contents of this book may be reproduced or transmitted in any form or by any means without the written permission of the publisher.
Library of Congress Control Number: 2012944940
ISBN: 978-0-7356-6681-8
Printed and bound in the United States of America.
First Printing

Microsoft Press books are available through booksellers and distributors worldwide. If you need support related to this book, email Microsoft Press Book Support at mspinput@microsoft.com. Please tell us what you think of this book at http://www.microsoft.com/learning/booksurvey.
Microsoft and the trademarks listed at http://www.microsoft.com/about/legal/en/us/IntellectualProperty/Trademarks/EN-US.aspx are trademarks of the Microsoft group of companies. All other marks are property of their respective owners.

The example companies, organizations, products, domain names, email addresses, logos, people, places, and events depicted herein are fictitious. No association with any real company, organization, product, domain name, email address, logo, person, place, or event is intended or should be inferred.

This book expresses the author's views and opinions. The information contained in this book is provided without any express, statutory, or implied warranties. Neither the authors, Microsoft Corporation, nor its resellers, or distributors will be held liable for any damages caused or alleged to be caused either directly or indirectly by this book.

- Acquisitions Editor: Devon Musgrave
- Developmental Editors: Devon Musgrave and Carol Dillingham
- Project Editor: Carol Dillingham
- Editorial Production: Megan Smith-Creed
- Technical Reviewer: Pierce Bizzaca; Technical Review services provided by Content Master, a member of CM Group, Ltd.
- Copyeditor: Julie Hotchkiss
- Indexer: Peri Weinberg-Schenker
- Cover: Twist Creative • Seattle

This book is dedicated to my beloved wife, Sylvie. Without you, your patience, and all you do for me, nothing could be possible.

## Contents at a Glance

- Introduction .................................................................... xi

## PART I KINECT AT A GLANCE

- CHAPTER 1 A bit of background ................................................ 3

- CHAPTER 2 Who's there? ........................................................ 11

## PART II INTEGRATE KINECT IN YOUR APPLICATION

- CHAPTER 3 Displaying Kinect data ............................................ 27

- CHAPTER 4 Recording and playing a Kinect session ........................ 49

## PART III POSTURES AND GESTURES

- CHAPTER 5 Capturing the context ............................................. 75

- CHAPTER 6 Algorithmic gestures and postures ............................... 89

- CHAPTER 7 Templated gestures and postures ................................. 103

- CHAPTER 8 Using gestures and postures in an application ................. 127

## PART IV CREATING A USER INTERFACE FOR KINECT

- CHAPTER 9 You are the mouse! ................................................ 149

- CHAPTER 10 Controls for Kinect .............................................. 163

- CHAPTER 11 Creating augmented reality with Kinect ....................... 185

- Index ............................................................................ 201

## Contents

- Introduction .................................................................... xi

## PART I KINECT AT A GLANCE

### Chapter 1 A bit of background .................................... 3

- The sensor .................................................................... 3
- Limits ........................................................................ 4
- The Kinect for Windows SDK ........................................ 5
- Using a Kinect for Xbox 360 sensor with a developer computer . 6
- Preparing a new project with C++ ................................ 6
- Preparing a new project with C# ................................ 7
- Using the Kinect for Windows SDK ................................ 8

### Chapter 2 Who's there? ............................................ 11

- SDK architecture ........................................................ 11
- The video stream ........................................................ 12
- Using the video stream .............................................. 12
- Getting frames .......................................................... 13
- The depth stream ........................................................ 14
- Using the depth stream .............................................. 14
- Getting frames .......................................................... 15
- Computing depth data ................................................ 16
- The audio stream ........................................................ 17
- Skeleton tracking ........................................................ 19
- Tracking skeletons ...................................................... 22
- Getting skeleton data ................................................ 22
- Browsing skeletons .................................................... 22

What do you think of this book? We want to hear from you! Microsoft is interested in hearing your feedback so we can continually improve our books and learning resources for you. To participate in a brief online survey, please visit: microsoft.com/learning/booksurvey

## PART II INTEGRATE KINECT IN YOUR APPLICATION

### Chapter 3 Displaying Kinect data 27

- The color display manager ......... 27

- The depth display manager ......... 32

- The skeleton display manager ......... 37

- The audio display manager ......... 46

### Chapter 4 Recording and playing a Kinect session 49

- Kinect Studio ......... 49

- Recording Kinect data ......... 50

- Recording the color stream ......... 51

- Recording the depth stream ......... 52

- Recording the skeleton frames ......... 53

- Putting it all together ......... 54

- Replaying Kinect data ......... 57

- Replaying color streams ......... 59

- Replaying depth streams ......... 61

- Replaying skeleton frames ......... 62

- Putting it all together ......... 63

- Controlling the record system with your voice ......... 69

## PART III POSTURES AND GESTURES

### Chapter 5 Capturing the context 75

- The skeleton's stability ......... 75

- The skeleton's displacement speed ......... 79

- The skeleton's global orientation ......... 82

- Complete ContextTracker tool code ......... 83

- Detecting the position of the skeleton's eyes ......... 86

### Chapter 6 Algorithmic gestures and postures 89

- Defining a gesture with an algorithm .... 89

- Creating a base class for gesture detection .... 90

- Detecting linear gestures .... 95

- Defining a posture with an algorithm .... 98

- Creating a base class for posture detection .... 98

- Detecting simple postures .... 99

### Chapter 7 Templated gestures and postures 103

- Pattern matching gestures .... 103

- The main concept in pattern matching .... 104

- Comparing the comparable .... 104

- The golden section search .... 110

- Creating a learning machine .... 116

- The RecordedPath class .... 116

- Building the learning machine .... 118

- Detecting a gesture .... 119

- Detecting a posture .... 121

- Going further with combined gestures .... 123

### Chapter 8 Using gestures and postures in an application 127

- The Gestures Viewer application .... 127

- Creating the user interface .... 129

- Initializing the application .... 131

- Displaying Kinect data .... 136

- Controlling the angle of the Kinect sensor .... 138

- Detecting gestures and postures with Gestures Viewer .... 139

- Recording and replaying a session .... 139

- Recording new gestures and postures .... 141

- Commanding Gestures Viewer with your voice .... 143

- Using the beam angle .... 143

- Cleaning resources .... 144
