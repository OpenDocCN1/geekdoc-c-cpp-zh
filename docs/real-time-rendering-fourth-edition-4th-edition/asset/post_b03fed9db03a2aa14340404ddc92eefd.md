
When all is said and done, code needs to be written. With the rise of GitHub, Bitbucket, and similar repositories, there is a rich storehouse to draw upon. The hard part is knowing what does not fall under Sturgeon's Law. Products such as the Unreal Engine have made their source open access, and thus an incredible resource. The ACM is now encouraging code to be released for any technical article published. Authors you respect sometimes have their code available. Search around.

One site of particular note is Shadertoy, which often uses ray marching in a pixel shader to show off various techniques. While many programs are first and foremost eye candy, the site has numerous educational demos, all with code visible, and all runnable within your browser. Another source for browser-based demos is the three.js repository and related sites. “Three” is a wrapper around WebGL that encourages experimentation, as just a few lines of code produces a rendering. The ability to publish demos on the web for anyone to run and dissect, just a hyperlink click away, is wonderful for educational uses and for sharing ideas. One of the authors of this book created an introductory graphics course for Udacity based on three.js [645].

We refer you one more time to our website at realtimerendering.com. There you will find many other resources, such as lists of recommended and new books (including a few that are free and of high quality [301, 1729]), as well as pointers to worthwhile blogs, research sites, course presentations, and many other sources of information. Happy hunting!

Our last words of advice are to go and learn and do. The field of real-time computer graphics is continually evolving, and new ideas and features are constantly being invented and integrated. You can be involved. The wide array of techniques employed can seem daunting, but you do not need to implement a laundry list of buzzwords-du-jour to get good results. Cleverly combining a small number of techniques, based on the constraints and visual style of your application, can result in distinctive visuals. Share your results on GitHub, which can also be used to host a blog. Get involved!

One of the best parts of this field is that it reinvents itself every few years. Computer architectures change and improve. What did not work a few years ago may now be worth pursuing. With each new GPU offering comes a different mix of functionality, speed, and memory. What is efficient and what is a bottleneck changes and evolves. Even areas that seem old and well-established are worth revisiting. Creation is said to be a matter of bending, breaking, and blending other ideas, not making something from nothing.

This edition comes 44 years after one of the milestone papers in the field of computer graphics, “A Characterization of Ten Hidden-Surface Algorithms” by Sutherland, Sproull, and Schumacker, published in 1974 [1724]. Their 55-page paper is an incredibly thorough comparison. The algorithm described as “ridiculously expensive,” the brute-force technique not even dignified with a researcher’s name, and mentioned only in the appendices, is what is now called the z-buffer. In fairness, Sutherland was the adviser of the inventor of the z-buffer, Ed Catmull, whose thesis discussing this concept would be published a few months later [237]. This eleventh hidden-surface technique won out because it was easy to implement in hardware and because memory densities went up and costs went down. The “Ten Algorithms” survey done by Sutherland et al. was perfectly valid for its time. As conditions change, so do the algorithms used. It will be exciting to see what happens in the years to come. How will it feel when we look back on this current era of rendering technology? No one knows, and each person can have a significant effect on the way the future turns out. There is no one future, no course that must occur. You create it.

What do you want to do next? (CD PROJEKT®, The Witcher® are registered trademarks of CD PROJEKT Capital Group. The Witcher game © CD PROJEKT S.A. Developed by CD PROJEKT S.A. All rights reserved. The Witcher game is based on the prose of Andrzej Sapkowski. All other copyrights and trademarks are the property of their respective owners.)

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_1069_0.png)

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_1070_0.png)

Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## Bibliography

- [1] Aalto, Tatu. “Experiments with DirectX Raytracing in Remedy’s Northlight Engine,” Game Developers Conference, Mar. 19, 2018. Cited on p. 1044
- [2] Aaltoen, Sebastian. “Modern Textureless Deferred Rendering Techniques,” Beyond3D Forum, Feb. 28, 2016. Cited on p. 906, 907
- [3] Abbaris, Wasim. “Practical Analytic 2D Signed Distance Field Generation,” in ACM SIGGRAPH 2016 Talks, article no. 68, July 2016. Cited on p. 677, 678
- [4] Abrash, Michael. Michael Abrash’s Graphics Programming Black Book, Special Edition, The Coriolis Group, Inc., 1997. Cited on p. 823
- [5] Abrash, Michael. “Latency—The sine qua non of AR and VR,” Ramblings in Valve Time blog, Dec. 29, 2012. Cited on p. 920, 939
- [6] Abrash, Michael. “Raster-Scan Displays: More Than Meets The Eye,” Ramblings in Valve Time blog, Jan. 28, 2013. Cited on p. 922, 1012
- [7] Abrash, Michael. “Down the VR Rabbit Hole: Fixing Judder,” Ramblings in Valve Time blog, July 26, 2013. Cited on p. 935, 1011
- [8] Abrash, Michael. “Oculus Chief Scientist Predicts the Next 5 Years of VR Technology,” Road to VR website, Nov. 4, 2016. Cited on p. 931, 932
- [9] Adams, Ansel, The Camera, Little, Brown and Company, 1980. Cited on p. 291
- [10] Adams, Ansel, The Negative, Little, Brown and Company, 1981. Cited on p. 289, 291
- [11] Adams, Ansel, The Print, Little, Brown and Company, 1983. Cited on p. 291
- [12] Adorjan, Matthias, OpenSFM: A Collaborative Structure-from-Motion System, Diploma thesis in Visual Computing, Vienna University of Technology, 2016. Cited on p. 574, 575
- [13] Aila, Timo, and Ville Miettinen, “dPVS: An Occlusion Culling System for Massive Dynamic Environments,” IEEE Computer Graphics and Applications, vol. 24, no. 2, pp. 86–97, Mar. 2004. Cited on p. 666, 821, 839, 850, 879
- [14] Aila, Timo, and Samuli Laine, “Atlas-Free Shadow Maps,” in Eurographics Symposium on Rendering, Eurographics Association, pp. 161–166, June 2004. Cited on p. 260
- [15] Aila, Timo, and Samuli Laine, “Understanding the Efficiency of Ray Traversal on GPUs,” High Performance Graphics, June 2009. Cited on p. 511
- [16] Aila, Timo, Samuli Laine, and Tero Karras, “Understanding the Efficiency of Ray Traversal on GPUs—Kepler and Fermi Addendum,” Technical Report NVR-2012-02, NVIDIA, 2012. Cited on p. 511, 961
- [17] Airey, John M., John H. Rohlf, and Frederick P. Brooks Jr., “Towards Image Realism with Interactive Update Rates in Complex Virtual Building Environments,” ACM SIGGRAPH Computer Graphics (Symposium on Interactive 3D Graphics), vol. 24, no. 2, pp. 41–50, Mar. 1990. Cited on p. 687, 837
- [18] Airey, John M., Increasing Update Rates in the Building Walkthrough System with Automatic Model-Space Subdivision and Potentially Visible Set Calculations, PhD thesis, Technical Report TR90-027, Department of Computer Science, University of North Carolina at Chapel Hill, July 1990. Cited on p. 837
- [19] Akeley, K., P. Haeberli, and D. Burns, tomehc, a C-program on the SGI Developer’s Toolbox CD, 1990. Cited on p. 692
- [20] Akeley, Kurt, and Pat Hanrahan, “Real-Time Graphics Architectures,” Course CS448A Notes, Stanford University, Fall 2001. Cited on p. 1040
- [21] Akenine-Möller, Tomas, “Fast 3D Triangle-Box Overlap Testing,” journal of graphics tools, vol. 6, no. 1, pp. 29–33, 2001. Cited on p. 974, 975
- [22] Akenine-Möller, Tomas, and Jacob Ström, “Graphics for the Masses: A Hardware Rasterization Architecture for Mobile Phones,” ACM Transactions on Graphics, vol. 22, no. 3, pp. 801–808, 2003. Cited on p. 146, 1015, 1027
- [23] Akenine-Möller, Tomas, and Ulf Assarsson, “On the Degree of Vertices in a Shadow Volume Silhouette,” journal of graphics tools, vol. 8, no. 4, pp. 21–24, 2003. Cited on p. 667
- [24] Akenine-Möller, T., and T. Aila, “Conservative and Tiled Rasterization Using a Modified Triangle Setup,” journal of graphics tools, vol. 10, no. 3, pp. 1–8, 2005. Cited on p. 996, 1001
- [25] Akenine-Möller, Tomas, and Björn Johansson, “Performance per Watt,” Journal of Computer Graphics Techniques, vol. 1, no. 18, pp. 37–41, 2012. Cited on p. 790
- [26] Akenine-Möller, Tomas, “Some Notes on Graphics Hardware,” Tomas Akenine-Möller webpage, Nov. 27, 2012. Cited on p. 999, 1000
- [27] Akin, Attila, “Pushing the Limits of Realism of Materials,” Marwall Render blog, Nov. 26, 2014. Cited on p. 362, 363
- [28] Alexa, Marc, “Recent Advances in Mesh Morphing,” Computer Graphics Forum, vol. 21, no. 2, pp. 173–197, 2002. Cited on p. 87, 88, 102
- [29] Alexa, M., and T. Boubekeur, “Subdivision Shading,” ACM Transactions on Graphics, vol. 27, no. 5, pp. 142:1–142:13, 2008. Cited on p. 767
- [30] Aliaga, Daniel G., and Anselmo Lastra, “Automatic Image Placement to Provide a Guaranteed Frame Rate,” in SIGGRAPH ’99: Proceedings of the 26th Annual Conference on Computer Graphics and Interactive Techniques, ACM Press/Addison-Wesley Publishing Co., pp. 307–316, Aug. 1999. Cited on p. 561
- [31] AMD, “AMD PowerTune Technology,” AMD website, 2011. Cited on p. 789
- [32] AMD, “AMD Graphics Cores Next (GCN) Architecture,” AMD website, 2012. Cited on p. 1036
- [33] AMD, “Asynchronous Shaders: Unlocking the Full Potential of the GPU,” AMD website, 2015. Cited on p. 1036
- [34] AMD, “Radeon: Dissecting the Polaris Architecture,” AMD website, 2016. Cited on p. 1038
- [35] AMD, “Radeon’s Next-Generation Vega Architecture,” AMD website, 2017. Cited on p. 1035, 1036, 1037
- [36] AMD, GPUPopen, “TressFX,” GitHub repository, 2017. Cited on p. 642, 644, 647
- [37] American Society for Photogrammetry & Remote Sensing, “LAS Specification, Version 1.4—R13,” asprs.org, July 15, 2013. Cited on p. 573
- [38] Anagnostou, Kostas, “How Unreal Renders a Frame,” Interplay of Light blog, Oct. 24, 2017. Cited on p. 895, 905, 913
- [39] Anderson, Eric A., “Building Occlusion: Cyan’s Custom UE4 Art Tools,” Game Developers Conference, Mar. 2016. Cited on p. 366
