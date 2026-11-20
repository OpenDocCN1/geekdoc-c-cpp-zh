![](bbox=[0.136, 0.04, 0.863, 0.43])

# Figure 5.10 Our background image

With this image we will be able to see what is going on with the scale mode. We have four hearts, one in each corner, and we will know based on the placement of these images whether the entire image shows. Which scale mode would be the best if we want to keep the aspect ratio of our image and we want to make sure the whole thing shows? AspectFit guarantees us that our scene will fit and not be cropped, but it might be letterboxed. Fill also guarantees this, but it will not keep the aspect ratio. Let’s try AspectFit first and see what happens. In the project file explorer open up Assets.xcassets and remove the spaceship image set by selecting it and pressing Delete on your keyboard. Select all three images and drag them into the library. Your asset library should now look something like what’s shown in Figure 5.11.

![](bbox=[0.078, 0.67, 0.921, 0.8])

# Figure 5.11 Asset library with three images

Because we named the files bg, bg@2x, and bg@3x, Xcode knows what each file is. Of course, you can drag in files manually, but this works in one fell swoop.