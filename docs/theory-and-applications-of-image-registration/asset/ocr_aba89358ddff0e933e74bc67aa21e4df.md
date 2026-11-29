# # A

# # Image Registration Software

The results reported in this monograph can be reproduced with the accompanying software packages. The software package for each chapter implements the various algorithms described in that chapter.

The software packages are intended as learning tools for readers of the book to learn the algorithms through practice. They are not intended for commercial use.

The software packages use the OpenCV [1] library functions to read and save images and use the OpenGL [2] library functions to display images.

The software packages have been compiled with Visual Studio on a computer running the Microsoft Windows Operating System (OS); therefore, the software packages run only on computers running Windows OS.

The following sections serve as the user's guide to the software packages. The software packages and sample images can be downloaded from http://www.imgtsr.com/WileyRegistrationBook.html. If the website cannot be reached for some reason, contact the author directly at arthur.goshtasby@gmail.com for the software and the images.

# ## A.1 Chapter 2: Image Orientation Detection

# ### A.1.1 Introduction

An image of a natural scene will very likely have a preferred or dominant orientation. Since image orientation is a property of the scene, when two images of a scene are taken, by finding the orientation of each image, the images can be brought to the same orientation. Just like humans that can find an object in an image more easily if the object appears upright than at an angle, computer algorithms can more easily find an object (template) in the test image if the object is in the orientation it is seen in the reference image. This software finds the orientation of an image and shows the orientation by a yellow line over the image.