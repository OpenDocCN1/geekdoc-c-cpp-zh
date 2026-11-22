
controller design with MATLAB® simulation, are also involved in these projects. The related API functions for these peripherals are introduced in this chapter.

Chapter 11: Provides detailed discussion about the ARM® Cortex®-M4 Floating Point Unit (FPU). First the single-precision and double-precision floating point numbers and protocols are introduced. Then the FPU architecture applied in the Cortex-M4 MCU is discussed in details. All control registers used for the FPU are discussed and illustrated in detail. The FPU-related API functions provided by the TivaWare™ Peripheral Driver Library are also discussed. Finally a real example project is provided to illustrate how to use the FPU to perform some sophisticated floating point data operations.

Chapter 12: Provides detailed discussion about the ARM® Cortex®-M4 Memory Protection Unit (MPU). An overview about the MPU is provided first in this chapter. All control registers used for the MPU is discussed and illustrated in details. The MPU-related API functions provided by the TivaWare™ Peripheral Driver Library are also discussed. Finally a real example project is provided to illustrate how to use the MPU to perform desired protection functions for the selected memory regions.

- Appendix A—Provides instructions about downloading and installing the Keil® MDK-ARM® 5.1 IDE.
- Appendix B—Provides instructions about downloading and installing the TivaWare™ SW-EK-TM4C123GXL Software Package.
- Appendix C—Provides instructions about downloading and installing the Stellaris ICDI and Virtual COM Port.
- Appendix D—Provides the Tiva™ C Series TM4C123G Based EVB Hardware Setup.
- Appendix E—Provides a set of CMSIS Core-Specific Intrinsic Functions.

## 1.7 HOW THIS BOOK IS ORGANIZED AND HOW TO USE THIS BOOK

This book is designed for both college students who are new to ARM® Cortex®-M4 microcontroller system and professional application programmers who have professional experience in this topic.

Chapters 2–9 provide fundamental and professional introductions and discussions about the most popular ARM® Cortex®-M4 MCU applications with the most widely used peripherals, such as flash memory and EEPROM, ADC, DAC, PWM, UART, USB, I2C, SSI, LCD, and GPTM. Some other peripherals, including the CAN, ACMP, and QEI, are discussed in Chapter 10. Two optional components, FPU and MPU, are discussed in Chapters 11 and 12.

Based on the organization of this book we described above, this book can be used as two categories such as Level I and Level II, which is shown in Figure 1.2.

For undergraduate or graduate college students or beginning software programmers, it is highly recommended to learn and understand the contents of Chapters 2–9 since those are fundamental knowledge and techniques used in the ARM® Cortex®-M4 microcontroller programming and implementations (Level I). For the material in Chapters 10–12, they are only related to the additional and optional peripherals and components used in the ARM® Cortex®-M4 microcontroller programming, and it is optional to instructors and it depends on the time and schedule (Level II).

![](img/29c1e26d256d271a32813b5132218e81_47_0.png)

## 1.8 HOW TO USE THE SOURCE CODE AND SAMPLE PROJECTS

All projects in the book can be divided into two parts: the class projects and the lab projects. All source codes for those projects are available in the book. However, all class projects are available to both instructors and students, but the lab projects are only available to instructors since students need to build these lab projects themselves. All source codes for these projects have been debugged and tested, and they are ready to be executed in any TM4C123GXL EVB.

All class projects are categorized into the associated chapters that are located at the folder ARM Class Projects that is located at the site http://booksupport.wiley.com. You need to use either the book ISBN, the book Title, or the Author name to access and download these projects into your computer and run each project as you like. To successfully run those projects on your computer, the following conditions must be met:

- 1. The Keil™ MDK-ARM® 5.1 and above IDE must be installed in your computer.
- 2. The TivaWare™ SW-EK-TM4C123GXL Software Package should be installed in your computer, and this package must be installed if you want to use any API function provided by TivaWare™ Peripheral Driver Library.
- 3. The Stellaris ICDI and Virtual COM Port driver must be installed in your computer.
- 4. The TM4C123GXL EVB and EduBASE ARM™ Trainer must be installed and connected to your host computer.

Refer to Appendices A–C to complete steps 1–3, and refer to Appendix D for step 4. All book-related teaching and learning materials, including the class projects, lab projects, appendices, faculty teaching slides, and homework solutions, can be found from the associated folders located at the Wiley Book Support site, as shown in Figure 1.3.

These materials are categorized and stored at different folders in two different sites based on the teaching purpose (for instructors) and learning purpose (for students).

### FOR INSTRUCTORS:

instructor materials are available upon request from the book listing on: www.wiley.com

- ARM Class Projects
  - Chapter 1 | 1 Project
  - Chapter 2 | 4 Projects
  - Chapter 3 | 4 Projects
  - Chapter 4 | 6 Projects
  - Chapter 5 | 7 Projects
  - Chapter 6 | 4 Projects
  - Chapter 7 | 7 Projects
  - Chapter 8 | 9 Projects
  - Chapter 9 | 7 Projects
  - Chapter 10 | 6 Projects
  - Chapter 11 | 1 Project
  - Chapter 12 | 1 Project
- Appendices
  - Appendix A
  - Appendix B
  - Appendix C
  - Appendix D
  - Appendix E
- ARM Lab Projects
  - Chapter 4 | 4 Projects
  - Chapter 5 | 6 Projects
  - Chapter 6 | 9 Projects
  - Chapter 7 | 5 Projects
  - Chapter 8 | 6 Projects
  - Chapter 9 | 5 Projects
  - Chapter 10 | 4 Projects
  - Chapter 11 | 1 Project
  - Chapter 12 | 1 Project
- Teaching PPT
  - Chapter 1.ppt
  - Chapter 2.ppt
  - Chapter 3.ppt
  - Chapter 4.ppt
  - Chapter 5.ppt
  - Chapter 6.ppt
  - Chapter 7.ppt
  - Chapter 8.ppt
  - Chapter 9.ppt
  - Chapter 10.ppt
  - Chapter 11.ppt
  - Chapter 12.ppt
- HW/Solutions
  - HWSolution.pdf

### FOR STUDENTS:

http://booksupport.wiley.com

- ARM Class Projects
  - Chapter 3 | 1 Project
  - Chapter 4 | 4 Projects
  - Chapter 5 | 4 Projects
  - Chapter 6 | 6 Projects
  - Chapter 7 | 4 Projects
  - Chapter 8 | 7 Projects
  - Chapter 9 | 7 Projects
  - Chapter 10 | 6 Projects
  - Chapter 11 | 1 Project
  - Chapter 12 | 1 Project
- Appendices
  - Appendix A
  - Appendix B
  - Appendix C
  - Appendix D
  - Appendix E

### FOR INSTRUCTORS

- 1. ARM Class Projects Folder: Contains all class projects for different chapters.
- 2. ARMLab Projects Folder: Contains all lab projects included in the homework sections in different chapters. Students need to follow the directions provided in each homework lab section to build and develop these lab projects themselves.
- 3. Appendices Folder: Contains all Appendices (Appendices A–E) that provide useful references and practical instructions to download and install the ARM® Cortex®-M4 related development tools and kits.
- 4. TeachingPPT Folder: Contains all MS-PPT teaching slides for each chapter.
- 5. HWSolutions Folder: Contains a set of complete solutions for the homework developed and used in the book. The solutions are categorized and stored at the different chapter subfolder based on the book chapter sequence.

### FOR STUDENTS

- 1. ARM Class Projects Folder: Contains all class projects in different chapters. Students can download and run these class projects in their host computers after a suitable environment has been set up (refer to conditions listed above).
- 2. Appendices Folder: Contains all Appendices (Appendices A–E) that provide useful references and practical instructions to download and install the ARM® Cortex®-M4 related development tools and kits.

## 1.9 INSTRUCTORS AND CUSTOMERS SUPPORTS

The teaching materials for all chapters have been extracted and represented by a sequence of Microsoft PowerPoint files, each file for one chapter. The interested instructors can find those teaching materials from the folder TeachingPPT that is located at the site www.wiley.com, and those instructor materials are available upon request from the book listing on www.wiley.com.

A set of complete homework solution is also available upon request from the book listing on www.wiley.com.

E-mail support is available to readers of this book. When you send e-mail to us, please provide the following information:

- * The detailed description about your problems, including the error message and debug message as well as the error or debug number if it is provided.
- * Your name, job title, and company name.

Please send all questions to the e-mail address: ybai@ieee.org. Detailed structure and distribution of all book-related material in the Wiley site, including the teaching materials for instructors and learning materials for students, are shown in Figure 1.3.
