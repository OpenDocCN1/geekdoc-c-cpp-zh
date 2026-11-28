
## THE C++ STANDARD LIBRARY

SECOND EDITION

A Tutorial and Reference

NICOLAI M. JOSUTTIS

## The C++ Standard Library

## Second Edition

This page intentionally left blank

## The C++ Standard Library

## A Tutorial and Reference

## Second Edition

## Nicolai M. Josuttis

## Addison-Wesley

- Upper Saddle River, NJ • Boston • Indianapolis • San Francisco
- New York • Toronto • Montreal • London • Munich • Paris • Madrid
- Cape Town • Sydney • Tokyo • Singapore • Mexico City

Many of the designations used by manufacturers and sellers to distinguish their products are claimed as trademarks. Where those designations appear in this book, and the publisher was aware of a trademark claim, the designations have been printed with initial capital letters or in all capitals.

The author and publisher have taken care in the preparation of this book, but make no expressed or implied warranty of any kind and assume no responsibility for errors or omissions. No liability is assumed for incidental or consequential damages in connection with or arising out of the use of the information or programs contained herein.

The publisher offers excellent discounts on this book when ordered in quantity for bulk purchases or special sales, which may include electronic versions and/or custom covers and content particular to your business, training goals, marketing focus, and branding interests. For more information, please contact:

U.S. Corporate and Government Sales
(800) 382-3419
corpsales@pearsontechgroup.com
For sales outside the United States, please contact:
International Sales
international@pearson.com
Visit us on the Web: informit.com/aw

## Library of Congress Cataloging-in-Publication Data

Josuttis, Nicolai M.
The C++ standard library : a tutorial and reference / Nicolai M. Josuttis.—2nd ed.
p. cm.
Includes bibliographical references and index.
ISBN 978-0-321-63231-8 (hardcover : alk. paper)
1. C++ (Computer program language) I. Title.
QA76.73.C153169 2012
005.13'3--dc23
2011045071

Copyright © 2012 Pearson Education, Inc.

This book was typeset by the author using the LaTeX document processing system.

All rights reserved. Printed in the United States of America. This publication is protected by copyright, and permission must be obtained from the publisher prior to any prohibited reproduction, storage in a retrieval system, or transmission in any form or by any means, electronic, mechanical, photocopying, recording, or likewise. To obtain permission to use material from this work, please submit a written request to Pearson Education, Inc., Permissions Department, One Lake Street, Upper Saddle River, New Jersey 07458, or you may fax your request to (201) 236-3290.

ISBN-13: 978-0-321-63231-8
ISBN-10: 0-321-63231-5

Text printed in the United States on recycled paper at Edwards Brothers in Ann Arbor, Michigan.
First printing, March 2012

To those who care for people and mankind

This page intentionally left blank

## Contents

- Preface to the Second Edition ......... xxiii
- Acknowledgments for the Second Edition ......... xxiv
- Preface to the First Edition ......... xxv
- Acknowledgments for the First Edition ......... xxvi

## 1 About This Book ......... 1

- 1.1 Why This Book ......... 1
- 1.2 Before Reading This Book ......... 2
- 1.3 Style and Structure of the Book ......... 2
- 1.4 How to Read This Book ......... 4
- 1.5 State of the Art ......... 5
- 1.6 Example Code and Additional Information ......... 5
- 1.7 Feedback ......... 5

## 2 Introduction to C++ and the Standard Library ......... 7

- 2.1 History of the C++ Standards ......... 7
- 2.1.1 Common Questions about the C++11 Standard ......... 8
- 2.1.2 Compatibility between C++98 and C++11 ......... 9
- 2.2 Complexity and Big-O Notation ......... 10

## 3 New Language Features ......... 13

- 3.1 New C++11 Language Features ......... 13
- 3.1.1 Important Minor Syntax Cleanups ......... 13
- 3.1.2 Automatic Type Deduction with auto ......... 14
- 3.1.3 Uniform Initialization and Initializer Lists ......... 15
- 3.1.4 Range-Based for Loops ......... 17
- 3.1.5 Move Semantics and Rvalue References ......... 19
- 3.1.6 New String Literals ......... 23
- 3.1.7 Keyword noexcept ......... 24
- 3.1.8 Keyword constexpr ......... 26
- 3.1.9 New Template Features ......... 26
- 3.1.10 Lambdas ......... 28
- 3.1.11 Keyword decltype ......... 32
- 3.1.12 New Function Declaration Syntax ......... 32
- 3.1.13 Scoped Enumerations ......... 32
- 3.1.14 New Fundamental Data Types ......... 33
- 3.2 Old "New" Language Features ......... 33
- 3.2.1 Explicit Initialization for Fundamental Types ......... 37
- 3.2.2 Definition of main() ......... 37

## 4 General Concepts ......... 39

- 4.1 Namespace std ......... 39
- 4.2 Header Files ......... 40
- 4.3 Error and Exception Handling ......... 41
- 4.3.1 Standard Exception Classes ......... 41
- 4.3.2 Members of Exception Classes ......... 44
- 4.3.3 Passing Exceptions with Class exception_ptr ......... 52
- 4.3.4 Throwing Standard Exceptions ......... 53
- 4.3.5 Deriving from Standard Exception Classes ......... 54
- 4.4 Callable Objects ......... 54
- 4.5 Concurrency and Multithreading ......... 55
- 4.6 Allocators ......... 57

## 5 Utilities ......... 59

- 5.1 Pairs and Tuples ......... 60
- 5.1.1 Pairs ......... 60
- 5.1.2 Tuples ......... 68
- 5.1.3 I/O for Tuples ......... 74
- 5.1.4 Conversions between tuples and pairs ......... 75
- 5.2 Smart Pointers ......... 76
- 5.2.1 Class shared_ptr ......... 76
- 5.2.2 Class weak_ptr ......... 84
- 5.2.3 Misusing Shared Pointers ......... 89
- 5.2.4 Shared and Weak Pointers in Detail ......... 92
- 5.2.5 Class unique_ptr ......... 98
- 5.2.6 Class unique_ptr in Detail ......... 110
- 5.2.7 Class auto_ptr ......... 113
- 5.2.8 Final Words on Smart Pointers ......... 114
- 5.3 Numeric Limits ......... 115
- 5.4 Type Traits and Type Utilities ......... 122
- 5.4.1 Purpose of Type Traits ......... 122
- 5.4.2 Type Traits in Detail ......... 125
- 5.4.3 Reference Wrappers ......... 132
- 5.4.4 Function Type Wrappers ......... 133
- 5.5 Auxiliary Functions ......... 134
- 5.5.1 Processing the Minimum and Maximum ......... 134
- 5.5.2 Swapping Two Values ......... 136
- 5.5.3 Supplementary Comparison Operators ......... 138
- 5.6 Compile-Time Fractional Arithmetic with Class ratio<> ......... 140
- 5.7 Clocks and Timers ......... 143
- 5.7.1 Overview of the Chrono Library ......... 143
- 5.7.2 Durations ......... 144
- 5.7.3 Clocks and Timepoints ......... 149
- 5.7.4 Date and Time Functions by C and POSIX ......... 157
- 5.7.5 Blocking with Timers ......... 160
- 5.8 Header Files <cstddef>, <cstdbool>, and <cstring> ......... 161
- 5.8.1 Definitions in <cstddef> ......... 161
- 5.8.2 Definitions in <cstdbool> ......... 162
- 5.8.3 Definitions in <cstring> ......... 163

## 6 The Standard Template Library ......... 165

- 6.1 STL Components ......... 165
- 6.2 Containers ......... 167
- 6.2.1 Sequence Containers ......... 169
- 6.2.2 Associative Containers ......... 177
- 6.2.3 Unordered Containers ......... 180
- 6.2.4 Associative Arrays ......... 185
- 6.2.5 Other Containers ......... 187
- 6.2.6 Container Adapters ......... 188
- 6.3 Iterators ......... 188
- 6.3.1 Further Examples of Using Associative and Unordered Containers ......... 193
- 6.3.2 Iterator Categories ......... 198
