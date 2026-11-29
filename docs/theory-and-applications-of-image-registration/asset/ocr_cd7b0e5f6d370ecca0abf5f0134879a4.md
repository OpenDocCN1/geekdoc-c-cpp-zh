We understand that this is a subjective issue and will vary from user to user. Nevertheless, the multiview panoramas generated in this way naturally represent varying viewing angles (Fig. 10.28), and in an ideal case such as under a linear motion, the panoramas would be parallel-perspective.

# ### 10.5.4.2 Multiple Runs and Results

In addition to creating multiview panoramas for the base cycle, we use the base cycle as a reference panorama for subsequent cycles in the persistent imagery. For all frames in subsequent cycles, we developed a *spatiotemporal weighting method* to globally register each frame from its previous frame and from the base cycle, and we weight these two results once again using a distance metric such as SAD. This weighted result will handle drift as new frames arrive, allowing us to construct the panoramas in real time. Since the spatiotemporal method uses the base cycle, we are guaranteed to construct panoramas that are aligned across all cycles, and the panoramas are continuous.

The layered approach is used to generate sets of multiview mosaics from the base cycle as well as the subsequent cycles. Again, the multiperspective panoramic geometry here is the key factor that allows us to perform spatiotemporal alignment under obvious motion parallax, and the multiview panoramas preserve the motion parallax for 3-D reconstruction and visualization. Furthermore, the alignment of multiple runs also provides an efficient and effective way to detect changes over time, caused by movers (e.g., vehicles), illumination, and scene changes (such as new buildings). In fact, multiview mosaics can also be generated from aligned image frames that come from across all runs, providing dense imagery overlap for multiview mosaics. Work in this area is ongoing.

Figure 10.30a demonstrates the global motion path estimation of multiple cycles without our method (note the influence of drift on the path), while

![](bbox=[0.167, 0.656, 0.9, 0.822])

Figure 10.30 The CLUF 2007 sequence makes approximately four circular passes of an area. The units in both horizontal and vertical axes are in pixels. The dashed black box represents the last frame. Red boxes represent every 50th frame. (a) Image alignment without error correction. (b) Image alignment with error correction.