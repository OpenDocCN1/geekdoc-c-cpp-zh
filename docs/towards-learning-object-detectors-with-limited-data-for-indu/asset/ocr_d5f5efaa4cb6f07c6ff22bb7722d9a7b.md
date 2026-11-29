# 8 Conclusions and Outlook

# 8.1 Conclusions

This dissertation presented significant contributions to the field of FSOD, with a focus on addressing challenges related to limited data, robustness, and efficiency. Multiple novel FSOD frameworks were developed, each specifically tailored to tackle distinct challenges and constraints.

The first contribution was the CFA, designed to alleviate forgetting without increasing model capacity or inference time, ensuring efficient integration with existing few-shot detection frameworks. It derived a new gradient update rule that adaptively reweights the base and novel gradients, effectively reducing forgetting and promoting better knowledge transfer between base and novel classes. CFA serves as a plug-and-play module that can be integrated with various G-FSOD models. At the time of its publication, CFA demonstrated superior performance on both the base and novel detection tasks of MS-COCO and PASCAL-VOC datasets, achieving a new standard.

For the second contribution, a new G-FSOD framework, namely DeCRCN-UPPR, was designed. It leverages predictive uncertainties to refine object proposals in a stagewise manner. Estimating uncertainties provided valuable distributional information to reduce forgetting and enhance the novel detection performance. Moreover, attention blocks were appended to each R-CNN stage during novel training to selectively focus on discriminative features. Integrating multiple R-CNN stages and attention blocks significantly enhanced the detection performance for both base and novel classes.

To maintain privacy and memory constraints, the NIFF framework was introduced as the first DFKD paradigm for G-FSOD to alleviate forgetting without