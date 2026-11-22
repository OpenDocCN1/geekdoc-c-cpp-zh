+   (c) testing difficulties;
+   (d) configuration costs (may need special process);
+   (e) slower and more expensive prototyping;
+   (f) problems in mixing technologies;
+   (g) not appropriate for all systems.

Many of the potential difficulties in wafer-scale integration can be ameliorated by the choice of the correct architecture. It is clear, however, that these architectures must be regular and replicated.

# 6.7.1 Architecture for wsi

Architectures suitable for wsi are regular, contain few highly replicated modules and ideally contain only regular local communications. In this way both design effort, a major consideration, and the adverse effects of wire scaling are minimised. Some good architectures for wsi are memory, systolic arrays and processor arrays. But how good are these for processing data?

+   (i) Memory

Memory is one of the most ideal structures for wsi implementation. It is very regular, consists of a very small replicated module (a transistor and capacitor in dynamic RAM) and has regular interconnections, i.e. word and bit lines. It is not surprising, therefore, that it has been one of the most successful products to exploit redundancy. Although many experiments have been undertaken to construct wafer-scale circuits, it is in the area of yield enhancement of marginal state-of-the-art chips that the successes in memory design have been made commercially. However, memory does not perform processing, and the availability of cheap memory has perpetuated the von Neumann architecture, with its separate processor, control and memory unit.

+   (ii) Systolic arrays

Systolic arrays are regular arrays of simple finite state machines (fsm's), where each finite state machine in the array is identical. The name is derived from 'systole' a medical term describing the heart. A systolic algorithm relies on data from different directions arriving at cells in the array at regular intervals and being combined. Some state other than for the control of the local fsm may be involved. The algorithm therefore relies on the position of data and its propagation through the array. Although these machines are regular and contain simple cells, they do not perform very general purpose computations, or not until the fsm becomes a stored program machine, when they can be considered as processor arrays. See Moore et al (1987) for more information.