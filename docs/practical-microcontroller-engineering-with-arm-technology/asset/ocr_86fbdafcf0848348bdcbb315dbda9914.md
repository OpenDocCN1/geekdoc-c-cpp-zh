+   8.5.5 UART Module Initializations and Configurations 659

+   8.5.5.1 Initialize and Configure the UART-Related GPIO Ports and Pins 659

+   8.5.5.2 Initialize and Configure Clock Source and Baud Rate for the UART Module 659

+   8.5.5.3 Initialize and Configure the UART Module 660

+   8.5.6 Build an Example UART Module Project 660

+   8.5.6.1 Create a New UART Module Project DRAUART 661

+   8.5.6.2 Create a New C Source File 661

+   8.5.6.3 Set Up the Environment to Build and Run the Project 664

+   8.5.7 The UART API Functions Provided by the TivaWare™ Peripheral Driver Library 664

+   8.5.7.1 Clock Source for the Baud Rate Generator API Functions 665

+   8.5.7.2 Configure and Control the UART Modules API Functions 666

+   8.5.7.3 UART Send and Receive Data API Functions 667

+   8.5.7.4 UART Interrupt Handling API Functions 667

+   8.6 Chapter Summary 668

+   Homework 669

# Chapter 9 ARM® Cortex®-M4 Timer and USB Programming 691

+   9.1 Overview and Introduction 691

+   9.2 General-Purpose Timers 692

+   9.2.1 The GP TM Architecture and Functional Block Diagram 693

+   9.2.2 The General-Purpose Timer Module Components 694

+   9.2.2.1 Prescaler Registers 695

+   9.2.2.2 Match Registers 695

+   9.2.2.3 Shadow Registers 695

+   9.2.3 The General-Purpose Timer Module Operational Modes 695

+   9.2.3.1 One-Shot and Periodic Timer Mode 696

+   9.2.3.2 Periodic Snapshot Timer Mode 698

+   9.2.3.3 Wait-for-Trigger Mode 699

+   9.2.3.4 Real-Time Clock Timer Mode 699

+   9.2.3.5 Input Edge-Count Mode 699

+   9.2.3.6 Input Edge-Time Mode 700

+   9.2.3.7 PWM Mode 702

+   9.2.3.8 DMA Mode 703

+   9.2.3.9 Synchronizing GP Timer Blocks 703

+   9.2.3.10 Concatenated Modes 703

+   9.2.4 The General-Purpose Timer Module Registers 704

+   9.2.4.1 Timer A Control Register Group 704

+   9.2.4.1.1 GPTM Configuration Register (GPTMCFG) 705

+   9.2.4.1.2 GPTM Control Register (GPTMCTL) 705

+   9.2.4.1.3 GPTM Timer A Mode Register (GPTMTAMR) 705

+   9.2.4.1.4 GPTM Timer A Interval Load Register (GPTMTAILR) 705

+   9.2.4.1.5 GPTM Timer A Match Register (GPTMTAMATCHR) 706

+   9.2.4.1.6 GPTM Timer A Prescale Register (GPTMTAPR) 707