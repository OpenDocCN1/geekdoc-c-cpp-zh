![](bbox=[0.163, 0.113, 0.893, 0.313])

Figure 2.6: A depiction of the MHSA for a given input image. In vision transformers, the image is broken into patches of equal size. The MHSA outputs the attention maps.

# Vision Transformer

In 2020, Dosovitskiy et al. introduced the Vision Transformer (ViT) [Dos21] architecture for computer vision tasks, drawing inspiration from the remarkable progress made by transformer models in natural language processing. The core idea behind the vision transformers is the self-attention [Vas17] mechanism on the input image, which is regarded as a sequence of smaller patches. Self-attention allows the model to dynamically adjust its focus to different parts of the input, capturing long-range dependencies and fine-grained details.

# Multi-Head Self-Attention.

ViTs employ a Multi-Head Self-Attention (MHSA) approach [Dos21], where the self-attention mechanism is applied numerous times simultaneously with distinct learned linear projections in separate heads. The outputs of all the heads are then combined and linearly transformed to form the final output of the multi-head attention layer. This enables the model to govern the fusion of information across segments of an input sequence, thereby learning more powerful global and local representations. Formally, each head (h = 1,..., H) applies a learnable