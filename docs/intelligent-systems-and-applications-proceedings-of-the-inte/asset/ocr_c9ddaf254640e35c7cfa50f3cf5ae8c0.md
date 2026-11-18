and spinal cord [2]. The presence and spatial pattern of focal WM lesions on MRI (dissemination in space) and the appearance of new WM lesions (dissemination in time) are key components of current diagnostic criteria for MS [3].

Multiple sclerosis (MS) lesion is a disease of the central nervous system(CNS), affecting brain tissue, and leading to various symptoms such as motor impairment and neuropsychosocial problems [4]. Magnetic resonance imaging (MRI) has become an important imaging modality for understanding and managing several aspects of MS. MS lesions exhibit almost the same hyper-signals in T2-weighted and PD-weighted MRI, and hypo-signals in T1-weighted MRI, with respect to normal WM intensities. Many studies measure MS lesion volume using a single MR sequence or combining sequences. Such approaches include probabilistic methods, neural networks, Parzen windows, the Markov field random model, and the expectation-maximization algorithm [5]. These methods demand complex computational efforts to achieve good performance

In this study, we developed a new multispectral approach, called Constrained Energy Minimization (CEM), to overcome these difficulties for a study of MS lesion detection. The CEM has shown great success in hyperspectral target detection and classification [6-7]. It was designed based on a premise that no background information is required for target detection. More specifically, the only working knowledge of the CEM is the desired target. This advantage is particularly significant when the desired targets are present in an image with complicated background that involves many unknown and unidentified targets which are not of our interest. The CEM makes use of a finite impulse response (FIR) filter to linearly constrain a desired object while minimizing interfering effects caused by other unknown signal sources.

The aim of this study is to introduce a new multispectral approach for the validation of MS lesion volumetry.

# 2 Materials and Methods

# 2.1 Synthetic MS data

Synthetic data from the BrainWeb Simulated Brain Database [8] was used to evaluate the accuracy of MS lesions volume measurements by using the proposed method to analyze three sets of T1-weighted, T2-weighted and proton density images. The parameter setting includes 5-mm/0-mm slice thickness/gap, four noise levels of 0%, 1%, 3%, and 5%, and two levels of nonuniformity intensity, 0% and 20% for brain with MS lesions.

# 2.2 Constrained energy minimization (CEM)[6-7]

Let L be the number of differential image sequences which were acquired from magnetic resonance imaging (MRI). In this case, an MR image sequence is actually a collection of co-registered L spectral bands. So, an ith image pixel in an MR image sequence can be considered as an L-dimensional pixel vector, denoted by r_i =