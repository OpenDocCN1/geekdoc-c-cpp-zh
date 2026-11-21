# Sensitivity analysis for object recognition: validation phase

![](bbox=[0.165, 0.12, 0.855, 0.25])

# Sensitivity analysis for object recognition: run-time phase

![](bbox=[0.165, 0.3, 0.855, 0.38])

Figure 9.5 Sensitivity Analysis third-order meta-algorithmic pattern as deployed for the surveillance object recognition example described in the text. Note that the correct class can be determined in the deployment phase by downstream processing

open source OCR engines. This pattern is used to dynamically change the weighting of the individual generators, which in this case are the individual OCR engines.

The Proof by Task Completion pattern allows the overall system architecture to be switched between a variety of system deployment patterns as schematically depicted in Figure 9.6. Usually, this pattern is accompanied by a return-on-investment (ROI) model that provides an overall system cost, or cost equivalent, based on the system performance, accuracy, licensing costs, and other requirements.

For a document processing system that includes scanning of paper-based versions of a document workflow, an important ROI consideration is the relative cost of error versus the relative cost of the document analysis technologies, including OCR. In the simplest example, the cost of document analysis error is simply extra processing time. In this case, the expected number of classifications to be evaluated before the correct one is found (also described in the previous section), or E(classifications), is the governing factor in the TotalCost(processing) equation:

```
TotalCost(processing) = C(proc) x E(classifications).
```

Here, C(proc) is the cost of processing. The other factor in the ROI for this system is the cost of the document analysis engine, which here is confined to the cost of the OCR engine:

```
TotalCost(OCR) = C(OCR)/ndocuments.
```

Here, the cost of the OCR engine, C(OCR), is porated over the number of documents, ndocuments, that are processed. The total cost of the system is, for this simple model,

```
TotalCost(system) = C(proc) x E(classifications) + C(OCR)/ndocuments.
```