
- The experimental results show that increasing the size of the proposed 2-bit and 3-bit retention register between 20%~90% results in an improvement between 4.6%~12.72% and 3.3%~9.75% in required time.

- The experimental results show that compared with the original Dual Control Balloon Register (DCBR), the 2-bit and 3-bit retention registers can reduce area overhead by 27.1% and 34.7%, respectively.

The rest of this paper is organized as follow. Section 2 introduces the background of the BTI effect and the BTI model. Section 3 introduces the architecture of the parallel Multi-bit retention register. Section 4 details the experimental setup and results and Section 5 concludes this paper.

## 2 Preliminaries

### 2.1 Bias Temperature Instability (BTI) effect

The Bias Temperature Instability (BTI) effect causes the \(V_{th}\) degradation on a sleep transistor. When PMOS (NMOS) is always under constant stress, it is called the static NBTI (PBTI) effect. On the other hand, when both stress and recovery phases exist, this situation is called the dynamic NBTI (PBTI) effect. Fig. 1 shows the static and dynamic NBTI degradation for different input signal probabilities for 65nm PMOS transistors [18].

It can be observed that the static NBTI effect is significantly higher than the dynamic NBTI effect. Therefore, to accurately estimate the PBTI and NBTI degradation on the circuit, both the static and dynamic BTI are necessary to be considered.

![](img/207b1156b3e1975e9436d1783250becc_303_0.png)

Fig. 1. The static and dynamic NBTI degradation for input signal probabilities [18]

### 2.2 BTI Model

As mentioned before, the NBTI (PBTI) effect occurs when a PMOS (NMOS) transistor is under negative (positive) bias voltage, resulting in Vth increase. The Vth drift of PMOS (NMOS) transistor due to the static NBTI (PBTI) effect can be described by DC reaction-diffusion (RD) framework. If a transistor is under alternative stress and recovery phases, the DC RD model should be modified to an AC RD model [11][12]

```
\(\Delta V_{Th}(t) \cong K_{AC} \times t^n \cong \Delta(S, f) \times K_{DC} \times t^n\) (1)
```

where \(\alpha\) is a function of stress frequency (f) and signal probability (S). Since the impact of frequency is relatively insignificant, the effect of the signal frequency is ignored. KDC is a technology-dependent constant.

```
\(K_{DC} = A \times T_{OX} \times \sqrt{C_{OX}(V_{GS} - V_{TH})}\)
\(\times [1 - V_{DS}/a(V_{GS} - V_{TH})]\)
\(\times \exp(E_{OX}/E_0) \times \exp(-Ea/kT)\) (2)
```

where A is a constant, and Tox is the oxide thickness. Eox is the gate electric field, which is (VGS-Vth)/Tox, k is Boltzmann constant, and T is temperature. E0 and Ea are technology-independent characteristics of the reaction. More details about this model can be found in [16].

![](img/207b1156b3e1975e9436d1783250becc_304_0.png)

Fig. 2. Dual Control Balloon Register [6]

### 2.3 Dual Control Balloon Register architecture [6]

One of the widely used retention register is the Dual Control Balloon Register (DCBR), as shown in Fig. 2, is a register that maintain the register speed and clock-to-output performance. In the DCBR, it adds a high Vth latch, called retention latch, to a standard D-type flip-flop. This additional latch is an always-on circuit and holds the register state when the master-slave latches are power off. Two control signals, the “SAVE” signal and the “NRESTORE” signal, are needed to control the register. The “SAVE” signal is used to control the sampling of data in the “retention latch” (or called balloon latch).

When the “SAVE” signal is high, the state of the slave latch is copied into the “retention latch”. This state is maintained in the “retention latch” while the “SAVE” signal is low. The “NRESTORE” signal can control the state transition between “retention latch” and “master latch”. As the “NRESTORE” signal is de-asserted, the state in the “retention latch” is written back to the “master latch”.

The power-gated supply part uses low Vth transistors to improve the setup and hold time, and can be turned off in sleep mode to reduce the power consumption. In the always-on part, it stores the current state. Because the always-on part uses high Vth transistors, it can reduce the leakage and stabilize the stored data.

### 2.4 Serial Multi-bit Retention Register

Traditional retention register only can store single-bit data. However, if users want to store more than one bit, more retention registers are needed. Thus, the authors in [4] propose the multi-bit retention register (MBRR) design which can store multiple bits in a retention register to reduce the area overhead.

Fig. 3 shows the k-bit retention register structure. The single bit retention latch is changed to a k-bit shift register that uses high-Vth transistors. When the sleep signal comes and the “RETAIN” signal is asserted, the k-bit shift register is connected to the master flip-flop and needs k clock cycles to store k-bit data. During wakeup time, the stored data in the shift register is shifted to the master flip-flop and no external input can be sent to the master flip-flop. After k clock cycles, the MUX starts to receive the new input. During the active mode (the “RETAIN” signal is set to 0), the k-bit shift register is disconnected from the master flip-flop. However, this multi-bit retention register also suffers from both dynamic and static BTI effect and needs to be improved.

![](img/207b1156b3e1975e9436d1783250becc_305_0.png)

Fig. 3. Multi-bit retention register [4]

## 3 BTI effects on Multi-Bit Retention Register

### 3.1 Parallel Multi-bit retention register architecture

Although MBRR structure in [4] can store multiple bits in a retention register, if users want to retrieve a specific bit, the k-bit retention register shifts 1-bit at a time until the specific bit is shifted out. It takes longer time to obtain the specific data. Hence, this work proposes the 2-bit and 3-bit retention registers architecture which can directly obtain the specific bit. One thing that is important for a new multi-bit retention register is that it requires appropriate control method and data need to be written into correct retention latch. Therefore, the main idea of the proposed 2-bit and 3-bit retention register structure is that the new control signals have to be added to avoid writing data into the wrong retention latch.

Fig. 4 shows the proposed 2-bit retention register structure. The proposed structure is modified from the DCBR since the DCBR only uses one NOT gate to generate the SAVE signal and can achieve smaller required time. Besides this new retention register needs to store 2-bit data, a new control signal “CTRL1” is added to avoid writing data into the wrong retention latch. When the “CTRL1” signal is set to 0, the gate T2 is turned on and the gate T3 is turned off. The current state is copied to the retention latch 1. In the contrary, when the “CTRL1” signal is set to 1, the gate T2 is turned off and the gate T3 is turned on, the current state is stored into the retention latch 2. Since either the gate T2 or the gate T3 is turned on at a time, data do not write in the wrong retention latch.

When a 1-bit data need to be stored in the retention latch 1, it passes two gates (T1 and T2). Similarly, when a 1-bit data need to be stored in the retention latch 2, it also passes two gates (T1 and T3) as well. It can be observed that the number of the gates that 1-bit data passes in two cases are the same while storing a 1-bit data in two different latches.

When the RESTORE signal is set to 1 and the SAVE signal is set to 0, the retention register enters to the active mode and the states in the retention latch will be written back to the master latch. If the “CTRL1” signal is de-asserted, the state in the retention latch 1 is copied to the master latch. However, if the “CTRL1” signal is asserted, the state in the retention latch 2 is copied to the master latch.

![](img/207b1156b3e1975e9436d1783250becc_306_0.png)

Fig. 4. Proposed 2-bit retention register

![](img/207b1156b3e1975e9436d1783250becc_306_1.png)

Fig. 5. Proposed 3-bit retention registers

Fig. 5 shows the proposed 3-bit retention register architecture. Compared to the proposed 2-bit retention register, a new retention latch is added to connect to the retention latch 1. The “CTRL1” and “CTRL2” signals are added to avoid writing data in the wrong retention latch. When the “CTRL1” signal is set to 0, the “CTRL2” signal is used to decide which retention latch (latch 1 or latch 2) should be used to store the current data. If the “CTRL2” signal is de-asserted, the retention latch 1 is chosen to store the current state. In contrary, the retention latch 2 is chosen to store the current state. When the “CTRL1” signal is set to 1, the current data will be stored into the retention latch 3. Therefore, this 3-bit retention register architecture can correctly write data into latches.

When a 1-bit data needs to be stored in the retention latch 1, it passes through 3 gates (T1, T2 and T4 or T1, T2 and T5), and when a 1-bit data need to be stored in the retention latch 3, it passes through 2 gates (T1 and T3). It can be seen that the number of the gates that 1-bit data passes has one gate difference while storing a 1-bit data.

When the “RESTORE” signal is set to 1 and the “SAVE” signal is set to 0, the retention register enters to the active mode. If the “CTRL1” and “CTRL2” signals are de-asserted, the state in the retention latch 1 is written back to the master latch. If the “CTRL1” signal is de-asserted and the “CTRL2” signal is asserted, the state in the retention latch 2 is written back to the master latch. However, if the “CTRL1” is asserted, the state in the retention latch 3 is written back to the master latch. From the above explanation, it can be seen how data are written into three different latches.
