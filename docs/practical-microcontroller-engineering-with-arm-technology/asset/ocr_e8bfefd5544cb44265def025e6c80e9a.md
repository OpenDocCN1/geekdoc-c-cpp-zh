+   10.2.6.2.8 CAN IF1 Data A1, CAN IF1 Data A2, CAN IF1 Data B1, CAN IF1 Data B2 (CANIFIDA1–CANIFIDA2, CANIFIDB1–CANIFIDB2) Registers 832
+   10.2.6.3 The CAN Message Object Registers 833
+   10.2.7 The CAN Module Interfacing and External Control Signals 833
+   10.2.8 The CAN API Functions Provided by TivaWare™ Peripheral Driver Library 834
+   10.2.8.1 Special Data Structures and Enumerations Used in the CAN Programming 834
+   10.2.8.2 CAN Module Initialization and Configuration Functions 835
+   10.2.8.3 CAN Module Message Setting and Processing Functions 836
+   10.2.8.4 CAN Module Interrupt Configuration and Handle Functions 838
+   10.2.9 A CAN Module Implementation Example Project 838
+   10.2.9.1 Build a Simple CAN Self-Test Project 839
+   10.2.9.2 Build the Header File for the CAN Project CANLoopBack 840
+   10.2.9.3 Build the Source File for the CAN Project CANLoopBack 841
+   10.2.9.4 Set Up the Environment to Build and Run the Project 846
+   10.3 The Quadrature Encoder Interface (QEI) 847
+   10.3.1 Introduction to Quadrature Encoder 847
+   10.3.2 The Working Principle of the Increment Rotary Encoder 849
+   10.3.3 The Increment Rotary Encoder Applied in the Closed-Loop Control System 850
+   10.3.4 The Increment Rotary Encoder Applied in the TM4C123GH6PM MCU System 851
+   10.3.5 The QEI Module Registers 852
+   10.3.5.1 QEI Control and Status Registers 852
+   10.3.5.2 QEI Position Control Registers 854
+   10.3.5.3 QEI Velocity Control Registers 855
+   10.3.5.4 QEI Interrupt Processing Registers 855
+   10.3.6 The QEI Interfacing Signals and Related GPIO Pins 856
+   10.3.7 The QEI Initialization and Configuration Process 856
+   10.3.8 QEI API Functions Provided by the TivaWare™ Peripheral Driver Library 857
+   10.3.8.1 QEI Configuration and Enable API Functions 858
+   10.3.8.2 QEI Position Capture API Functions 858
+   10.3.8.3 QEI Velocity Capture API Functions 859
+   10.3.8.4 QEI Interrupt Handling API Functions 859
+   10.3.9 An Implementation of Using Rotary Encoder for a Closed-Loop Control System 860
+   10.3.9.1 Calibration of the Rotary Encoder 861
+   10.3.9.2 Build the Floating Chart for the Motor Closed-Loop Control System 867
+   10.3.9.3 Build the Closed-Loop Control Program Based on the Floating Chart 869
+   10.4 The Continuous and Discrete PID Closed-Loop Control System 871
+   10.4.1 Identify the Dynamic Model for the Motor Plant 873
+   10.4.1.1 Format the Input and Output Data for the DC Motor 874