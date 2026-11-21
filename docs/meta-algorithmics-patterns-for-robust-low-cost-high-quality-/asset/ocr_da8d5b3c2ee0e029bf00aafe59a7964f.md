| | Image Size (MB) | Q | P |
|---|---|---|---|
| Original image | 17.02 | 1.0 | N/A |
| Two subimages | 8.51 | 1.414 | 1.582 |
| Four subimages | 4.25 | 2.0 | 1.514 |
| Eight subimages | 2.13 | 2.828 | 1.451 |

There are a number of assumptions made in this section, mainly for the purpose of providing a fully transparent worked example. The first is that the data obtained for the large image are representative of what would be obtained for a large number of images that require document image processing. That is, the architecture finally deployed in Figure 5.7 is suitable for a large set of data. Fortunately, that is the case, as I have tested such a system on literally hundreds of thousands of document page images. The second assumption used in this section is perhaps more important to note. I have assumed that once the subimages are assigned to parallel pipelines, the throughput is limited by the maximum processing time required for any of the subimages. In practice, many images will be parallel processed at a time and so the impact of EP and %TI will generally be minimal—the more important predictor of system throughput will be the mean processing time. As such, the relative impact of parallel processing will be larger than shown in this example.

Given these cavets, then, this example shows that much of the improved throughput coincident with creating a document image processing serial process to parallelism by component is due to the *structural reframing* of the process, and not just the parallelism by itself. The importance of domain expertise for deciding on the final parallel system architecture (as in Figure 5.7) is also made apparent.

# 5.2.2 Image Understanding

# 5.2.2.1 Introduction

The second “core” application area to be considered in this chapter is image understanding. As described in Chapter 3, there is a plethora of important image understanding tasks, ranging from the mundane (image differencing to open automatic entrance doors) to the germane (face recognition, surveillance) to the arcane (medical image analysis, generalized scene recognition, augmented reality, etc.). In this section, rather than focus on the specific image understanding algorithms, I will focus on how parallelism by component can be deployed to simplify the downstream analysis.

In the example above (Section 5.2.1, document understanding), I showed that image segmentation plays a central role in extracting useful content from the document image. In the same manner, parallel processing by component for image understanding benefits from efficient preprocessing. However, unlike documents, which often use a Manhattan layout (meaning that successive horizontal and vertical “cuts” can break the document into its logical parts, or “regions”), general images have irregular (nonlinear) boundaries between objects of interest. As a consequence, the relatively simple, global thresholds such as those described in Kittler