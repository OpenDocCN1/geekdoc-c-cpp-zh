# Design of Low-Complexity 4-Path Dynamic Reconfigurable MDC FFT Processor

Trong-Yen Lee¹, Wei-Cheng Chen, and Chi-Han Huang

Department of Electronic Engineering, National Taipei University of Technology {tylee, t101418084}@ntut.edu.tw, kojo238@hotmail.com

Abstract. Fast Fourier Transform (FFT) plays an important role in Orthogonal Frequency-Division Multiplexing (OFDM) system. This work propose a 4-path Multipath Delay Commutator (MDC) which can increase throughput of FFT processor and propose a method of reducing Twiddle Factor (T. F.) computational circuit area by using trigonometric complementary theorem. The twiddle factor computational circuits can be reached by a right shift circuits, which reduced the design complexity. But different protocols use different FFT-Point. Partial Dynamic Reconfiguration (PDR) technique is using to reduce hardware area while keeping the flexibility of system design. This FFT processor used 64-Point FFT as a static area circuit, and configured other FFT Points as Reconfigurable Modules (RMs). System can configure 64 to 512-Point under different environment. And using PDR also reduced the occupied hardware resources. From experimental results shown that the proposed design can increase the throughput of FFT processor, and maximum reduce 76.6% number of slices and 58.4% number of flip-flops utilization.

Keywords: OFDM, Fast Fourier Transform, Partial Dynamic Reconfiguration

# 1 Introduction

Highly developed ICT industry follows complicated electronic circuits. These circuits occupy numerous hardware resources. Recently, the required functions in a system are increasing, and FPGA devices might not have enough hardware resource to support. Therefore, partial reconfigurable FPGA devices have the characteristic of reusing the same hardware resource in reconfigurable area. Partial reconfigurable Technique (PRT) in FPGA can improve hardware utilization, and then decrease circuit area and power consumption on designing a system.

Nowadays, OFDM is widely used in communication protocols, such as IEEE802.11,WiFi, IEEE802.16, WiMAX, 3GPP, Long Term Evolution (LTE) and so on. The FFT is an important function in OFDM, different communication systems usually have different FFT-Point[1] shown in Table 1. Because of the rapidly development of communication technology, the communication system must handle large amounts of data transformation. In order to obtain higher execution speed, Multi-input Multi-output (MIMO) architecture is applied to process FFT data. MIMO capable of promoting data capacity and throughput under limited bandwidth. And