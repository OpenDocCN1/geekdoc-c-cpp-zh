![](bbox=[0.248, 0.19, 0.792, 0.412])

Figure 21.10. A busy heads-up display that dominates the view. Note how HUD elements must be shifted for each eye in order to avoid confusing depth cues. A better solution is to consider putting such information into devices or displays that are part of the virtual world itself or on the player's avatar, since the user can tilt or turn their head [311]. To see the stereo effect here, get closer and place a small, stiff piece of paper perpendicular to the page between the images so that one eye looks at each. (Image courtesy of Oculus VR, LLC.)

See Figure 21.11. Basic parallax mapping's swimming problem is more noticeable in stereo, but can be improved by a simple correction factor [117]. In some circumstances more costly techniques, such as steep parallax mapping, parallax occlusion mapping (Section 6.8.1), or displacement mapping [1731], may be needed to produce a convincing effect.

![](bbox=[0.248, 0.632, 0.792, 0.772])

Figure 21.11. Normal maps for smaller surface features, such as the two textures on the left and in the middle, can work reasonably well in VR. Bump textures representing sizable geometric features, such as the image on the right, will be unconvincing up close when viewed in stereo [1823]. (Image courtesy of Valve.)