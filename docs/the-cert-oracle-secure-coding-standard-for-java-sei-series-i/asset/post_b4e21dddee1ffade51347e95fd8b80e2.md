
## THE CERT® ORACLE® SECURE CODING STANDARD FOR JAVA

![](img/b6259be037f5d5ecef45363bf3556257_0_0.png)

## The CERT® Oracle® Secure Coding Standard for Java™

## The SEI Series in Software Engineering

### Software Engineering Institute | Carnegie Mellon

![](img/b6259be037f5d5ecef45363bf3556257_2_0.png)

Addison-Wesley

Visit informit.com/sei for a complete list of available products.

The SEI Series in Software Engineering is a collaborative undertaking of the Carnegie Mellon Software Engineering Institute (SEI) and Addison-Wesley to develop and publish books on software engineering and related topics. The common goal of the SEI and Addison-Wesley is to provide the most current information on these topics in a form that is easily usable by practitioners and students.

Books in the series describe frameworks, tools, methods, and technologies designed to help organizations, teams, and individuals improve their technical or management capabilities. Some books describe processes and practices for developing higher-quality software, acquiring programs for complex systems, or delivering services more effectively. Other books focus on software and system architecture and product-line development. Still others, from the SEI's CERT Program, describe technologies and practices needed to manage software and network security risk. These and all books in the series address critical problems in software engineering for which practical solutions are available.

## The CERT® Oracle® Secure Coding Standard for Java™

Fred Long
Dhruv Mohindra
Robert C. Seacord
Dean F. Sutherland
David Svoboda

♦Addison-Wesley
Upper Saddle River, NJ • Boston • Indianapolis • San Francisco
New York • Toronto • Montreal • London • Munich • Paris • Madrid
Cape Town • Sydney • Tokyo • Singapore • Mexico City

## The SEI Series in Software Engineering

Many of the designations used by manufacturers and sellers to distinguish their products are claimed as trademarks. Where those designations appear in this book, and the publisher was aware of a trademark claim, the designations have been printed with initial capital letters or in all capitals.

CMM, CMMI, Capability Maturity Model, Capability Maturity Modeling, Carnegie Mellon, CERT, and CERT Coordination Center are registered in the U.S. Patent and Trademark Office by Carnegie Mellon University.

ATL, Architecture Tradeoff Analysis Method; CMM Integration; COTS Usage-Risk Evaluation; CURE; EPIC; Evolutionary Technology Acquisition; OCTAVE; SEI; SEI Best Practices; SEI Certified Software Risk Process Professional; IDEAL; Interim Profile; OAR; OCTAVE; Operationally Critical Threat, Asset, and Vulnerability Evaluation; Options Analysis for Reengineering; Personal Software Process; PLT; Product Line Technical Probe; PSP; SCAMPI; SCAMPI Lead Appraiser; SCAMPI Lead Assessor; SCE; SEI; SEPG; Team Software Process; and TSP are service marks of Carnegie Mellon University.

Special permission to reproduce portions of the CERT Oracle Secure Coding Standard for Java, © 2007–2011 by Carnegie Mellon University, in this book is granted by the Software Engineering Institute.

Many of the designations used by manufacturers and sellers to distinguish their products are claimed as trademarks. Where those designations appear in this book, and the publisher was aware of a trademark claim, the designations have been printed with initial capital letters or in all capitals.

The authors and publisher have taken care in the preparation of this book, but make no expressed or implied warranty of any kind and assume no responsibility for errors or omissions. No liability is assumed for incidental or consequential damages in connection with or arising out of the use of the information or programs contained herein.

The publisher offers excellent discounts on this book when ordered in quantity for bulk purchases or special sales, which may include electronic versions and/or custom covers and content particular to your business, training goals, marketing focus, and branding interests. For more information, please contact:

- U.S. Corporate and Government Sales
- (800) 382-3419
- corpsales@pearsontechgroup.com

- For sales outside the United States please contact:
- International Sales
- international@pearson.com

Visit us on the Web: informit.com/aw

## Library of Congress Cataloging-in-Publication Data

The CERT Oracle secure coding standard for Java / Fred Long ... [et al.]
p. cm. — (The SEI series in software engineering)

Includes bibliographical references and index.

- ISBN-13: 978-0-321-80395-9 (pbk. : alk. paper)
- ISBN-10: 0-321-80395-7 (pbk. : alk. paper)

- 1. Oracle (Computer file) 2. Computer security 3. Oracle
- (Computer file) 4. Computer programming—Standards. I. Long, F. W.
- (Frederick W.), 1947– II. Carnegie-Mellon University. CERT Coordination
- Center.
- QA76.73.J38C44 2012
- 005.8—dc23 2011072784

Copyright © 2012 Pearson Education, Inc.
All rights reserved. Printed in the United States of America. This publication is protected by copyright, and permission must be obtained from the publisher prior to any prohibited reproduction, storage in a retrieval system, or transmission in any form or by any means, electronic, mechanical, photocopying, recording, or likewise. To obtain permission to use material from this work, please submit a written request to Pearson Education, Inc., Permissions Department, One Lake Street, Upper Saddle River, New Jersey 07458, or you may fax your request to (201) 236-3290.

- ISBN-13: 978-0-321-80395-5
- ISBN-10: 0-321-80395-7

Text printed on recycled paper at Edwards Brothers in Ann Arbor, Michigan.
First printing, September 2011

To my late wife, Ann, for all her love, help, and support over the years.
—Fred Long

To my parents Deepak Mohindra, my grandmother Shashi Mohindra, and our very peppy, spotted Dalmatian Google.
—Dhruv Mohindra

To my wife, Alice, for making this book worthwhile, and to my parents, Bill and Lois, for making it possible.
—David Svoboda

To my wife, Rhonda, and our children, Chelsea and Jordan.
—Robert C. Seacord

For Libby, who makes everything worthwhile.
—Dean Sutherland

This page intentionally left blank

## Contents

- Foreword xvii
- Preface xix
- Acknowledgments xxxi
- About the Authors xxxiii

## Chapter 1 Introduction 1

- Misplaced Trust 2
- Injection Attacks 2
- Leaking Sensitive Data 4
- Leaking Capabilities 6
- Denial of Service 7
- Serialization 10
- Concurrency, Visibility, and Memory 11
- Principle of Least Privilege 18
- Security Managers 19
- Class Loaders 21
- Summary 21

## Chapter 2 Input Validation and Data Sanitization (IDS) 23

- Rules 23
- Risk Assessment Summary 24
- IDS00-J. Sanitize untrusted data passed across a trust boundary 24
- IDS01-J. Normalize strings before validating them 34
- IDS02-J. Canonicalize path names before validating them 36
- IDS03-J. Do not log unsanitized user input 41
- IDS04-J. Limit the size of files passed to ZipInputStream 43
- IDS05-J. Use a subset of ASCII for file and path names 46
- IDS06-J. Exclude user input from format strings 48
- IDS07-J. Do not pass untrusted, unsanitized data to the Runtime.exec() method 50
- IDS08-J. Sanitize untrusted data passed to a regex 54
- IDS09-J. Do not use locale-dependent methods on locale-dependent data without specifying the appropriate locale 59
- IDS10-J. Do not split characters between two data structures 60
- IDS11-J. Eliminate noncharacter code points before validation 66
- IDS12-J. Perform lossless conversion of String data between differing character encodings 68
- IDS13-J. Use compatible encodings on both sides of file or network I/O 71

## Chapter 3 Declarations and Initialization (DCL) 75

- Rules 75
- Risk Assessment Summary 75
- DCL00-J. Prevent class initialization cycles 75
- DCL01-J. Do not reuse public identifiers from the Java Standard Library 79
- DCL02-J. Declare all enhanced for statement loop variables final 81

## Chapter 4 Expressions (EXP) 85

- Rules 85
- Risk Assessment Summary 85
- EXP00-J. Do not ignore values returned by methods 86
- EXP01-J. Never dereference null pointers 88
- EXP02-J. Use the two-argument Arrays.equals() method to compare the contents of arrays 90
- EXP03-J. Do not use the equality operators when comparing values of boxed primitives 91
- EXP04-J. Ensure that autoboxed values have the intended type 97
- EXP05-J. Do not write more than once to the same variable within an expression 100
- EXP06-J. Do not use side-effecting expressions in assertions 103
