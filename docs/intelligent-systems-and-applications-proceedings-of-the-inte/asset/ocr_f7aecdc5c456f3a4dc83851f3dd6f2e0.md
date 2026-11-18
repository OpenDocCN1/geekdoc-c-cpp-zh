# # A New Single Image Deblurring Algorithm Using Hyper Laplacian Priors

Chia-Feng Chang 1 and Jiunn-Lin Wu 2*

1Department of Computer Science and Engineering, National Chung Hsing University, 402 Taichung, Taiwan chfcheng@gmail.com

2Department of Computer Science and Engineering, National Chung Hsing University, 402 Taichung, Taiwan jlwu@cs.nchu.edu.tw

**Abstract.** Motion blur is an ill-posed problem which has been addressed for a long time in digital photographing. It usually happened under the circumstance that surrounding light is not enough. Several methods had been proposed for this problem. However, ringing is inevitable artifacts arising from the deconvolution stage. To suppress undesirable artifacts, regularization based methods have been proposed using natural image priors to overcome the ill-posedness of deconvolution problem. These studies suggest that priors based on natural image statistics can regularize deblurring problems to yield better results. In this paper, we propose a new single image deblurring algorithm based on hyper-Laplacian priors. The hyper-Laplacian priors are applied to the PSF estimation process, which can precisely estimate blur kernel. Our method successfully reduces ringing artifacts while preserve edges. Experimental results show that our method has better image quality than other methods.

**Keywords:** Image Deconvolution, Hyper-Laplacian Priors, Shock Filter, Blind Deconvolution, Maximum a Posteriori.

# ## 1 Introduction

In past decade, image deblurring has become an important issue owing to the popularity of hand-held camera and smart phone. Under the dark environment, the movement of camera may cause motion blur happened in the image during photo capturing. The movement of camera can be view as a blur kernel called point spread function (PSF). If PSF is shift-invariant, the deblurring problem can be reduced to image deconvolution problem. According to known of PSF, the image deconvolution can be separated into two types, non-blind image deconvolution and blind image deconvolution. In non-blind deconvolution, the PSF is known; therefore blurred image with motion blur can be well recovery. Wiener filter [1] and Richardson-Lucy deconvolution [2] are well-known non-blind deconvolution algorithms which are good at image deblurring while PSF is not complicated. But in real cases, the PSF is unknown and more complex. If PSF is not estimated accurate enough, the deblurring process will failed. Blind