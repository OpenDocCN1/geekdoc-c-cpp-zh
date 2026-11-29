**entropy** *Entropy* measures the inability to correctly guess an outcome. In an image with very little variation, the likelihood that a guessed intensity will be correct is high, while in a highly detailed image, the likelihood that a guessed intensity will be correct is low.

**feature** A *feature* is a property that can be measured and represented by a number. Examples are intensity, gradient, distance, roundness, and so on.

**filter** A *filter* is an image operation that preserves image properties at some pixels while modifying image properties at other pixels. For example, a low-pass filter is an operation that preserves intensities in areas where there is very little variation and modifies intensities in areas where there is high variation, producing intensities in the output that are smoother than intensities in the input.

**gradient** *Gradient* is the same as the first derivative. *Intensity gradient* is the first-derivative intensity. In two and higher dimensions, gradient becomes a vector, which has magnitude and direction.

**homography** *Homography transformation*, also known as 2-D projective transformation, shows the relation between a planar scene and its image, or the relation between two images of a planar scene. The homography transformation preserves linearity. That is, lines in one image map to lines in another image. Homography does not preserve parallelism, angles, or distances.

**line** A *feature line*, or a *line* for short, is a geometric feature in an image that has position and orientation. The position of a line is the point on the line closest to the origin, and the orientation of the line is the angle the normal to the line makes with the x-axis. A line segment is a line that is delimited by two endpoints.

**mean** *Mean* is the same as average. A *mean filter* is an image operation that replaces the intensity at a pixel with the average of intensities at the neighboring pixels.

**median** *Median* is the mid-value. Having a sequence of values, ordered from the smallest to the largest, the median of the sequence is the mid-value in the sequence. A *median filter* is an image operation that replaces the intensity at a pixel with the median of intensities in a small patch centered at the pixel.

**noise** Noise can be radiometric or geometric. *Radiometric noise* is the uncertainty a sensor adds to captured intensities. Sensor noise is usually zero-mean (i.e., if intensity at a pixel is measured over a long period, the average intensity at the pixel will be close to the true intensity at the pixel). *Geometric noise* depends on the resolution of an image. Displacement of a scene point from its true position when projected to the image plane represents geometric noise. Geometric noise is also known as digital noise.