
### 3.3 Angle Measurement

To calculate the angle of object, we first need to obtain the angle of view. The angle of view can be obtained directly from Android API by calling:

```
android.hardware.Camera.Parameters.getHorizontalViewAngle();
android.hardware.Camera.Parameters.getVerticalViewAngle();
```

Here, we treat the lens as if it were a pinhole at distance S2 from the image plane. We can obtain S2 by \(tan(\frac{\theta}{2}) = \frac{S2}{2}\).

![](img/207b1156b3e1975e9436d1783250becc_1615_0.png)

Note that once S2 and the object size d are acquired, the angle of object can be proportionally calculated by \(\theta = 2arctan(\frac{d}{2S2})\).

### 3.4 Distance Measurement

In our computation, we use triangle functions to measure the distance between MRP and the camera. Based on the relative orientation of the object to the camera, we separate the distance measurement into three different cases.

**Basic Case** In this case, the MRP object is facing directly toward the center of the camera. Figure 3 illustrates an example of this case. This is the simplest case for distance measurement. In addition to the size of the MRP (denoted as H), the additional required parameter of the camera for visual-based localization includes the view of angle for the object (denoted as \(\theta\)). We can use the method mentioned in Section 3.3 to calculate \(\theta\). Once \(\theta\) is obtained, the distance between MRP and camera can be computed by \(Dc = \frac{H}{2} / tan(\frac{\theta}{2})\).

![](img/207b1156b3e1975e9436d1783250becc_1615_1.png)

**MRP Shifted on Object Plane** In this case, the MRP still facing toward the camera, but it is shifted by a distance on the direction perpendicular to the line between the MRP and the camera, as shown in Figure 4. We have found that if a MRP is shifted from the position directly facing the camera to the position up or down by a distance on the direction perpendicular to the line between the MRP and the camera, the projected image will remain the same size.

**Theorem 1.** The object have a fixed ratio to its projected image no matter how much of the distance it shifts on the direction perpendicular to the line between MRP and camera.

Proof. Let the object plane be parallel to the image plane. We first assume the distance between the object plane and the lens (denoted as $D_o$) to be $x$ times of the distance between the lens and the image plane (denoted as $D_p$). In addition, we assume $O_a$ to be originally facing directly to the camera and its projected image to be $P_a$, as shown in Figure 5. Based on triangle rules, we have

$$
P_a = D_p \tan(\alpha), O_a = D_o \tan(\alpha) = x(D_p \tan(\alpha)).
$$

Consequently,

$$
O_a = x(P_a)
$$

Now assume that the object is shifted up by a distance. Without loss of generality, let the new location of the object to be $O_b$ and its projected image to be $P_b$. In case when $O_a$ and $O_b$ do not overlap each other, as illustrated in Figure 5, we have

$$
P_b = D_p \tan(\alpha + \beta + \gamma) - D_p \tan(\alpha + \gamma) = D_p(\tan(\alpha + \beta + \gamma) - \tan(\alpha + \gamma)),
O_b = D_o \tan(\alpha + \beta + \gamma) - D_o \tan(\alpha + \gamma) = x D_p(\tan(\alpha + \beta + \gamma) - \tan(\alpha + \gamma)).
$$

Consequently,

$$
O_b = x(P_b)
$$

As a result, we have

$$
\frac{O_a}{O_b} = \frac{P_a}{P_b}.
$$

Based on the above proof, we know that the distance between object plane and camera ($D_o$) can be calculated directly from the size of the MRP projection.

However, the distance between two planes is not the actual distance between MRP and camera. To get the actual distance (denoted as $D_s$), the additional required parameter is the angle between object plane and image plane, denoted as $\mu$. We can obtain $\mu$ by detecting the position of MRP in camera image, and then using the angle measuring method mentioned in section 3.3. Once $\mu$ is obtained, according to the trigonometric functions, $D_s$ can be computed by $D_s = \frac{D_o}{\cos(\mu)}$.

![](img/207b1156b3e1975e9436d1783250becc_1616_0.png)

Fig. 5. Proof that object have a fixed ratio relationship with projecting image.

**Unparalleled Relationship** In this case, MRP is not facing toward object plane. This is just like MRP is rotated for an angle, as shown in Figure 6. In this case, the measured MRP size L2 will be smaller than its actual size L1. For the convenience of calculation, we assume that camera lens is located at an infinite distance, then the MRP has an orthogonal projection relationship [14] with the object plane as illustrated in Fig. 6. The additional required parameter for this case is the angle between MRP and image plane (denoted as δ), which can be obtained by calculating the difference of the orientation between MRP and camera. Unlike the orientation of the MRP, which is fixed and known, the orientation of the camera is dynamic. We use Android APIs to obtain the most recent orientation of the camera. Once δ is obtained, according to the trigonometric functions, we can compensate and compute the actual MRP image size L1 using L1 = L2 / cos(δ), then use L1 to calculate the distance between MRP and camera.

![](img/207b1156b3e1975e9436d1783250becc_1617_0.png)

Fig. 6. Measure distance if MRP rotates.

### 3.5 Coordinate System Transformation

Now we have the distance between camera and MRP, the orientation of camera, and the position of MRP in camera image. We can use these data to construct the vector V1 that extends from the mobile device to MRP. Table 1 summarizes the notation of different positions with respect to various reference systems.

| Reference system | MRP position | Camera position |
|---|---|---|
| Global | LLA_MRP | LLA_CAMERA |
| MRP | (0, 0, 0) | (x, y, z) |
| Mobile | (D, ζ, η) | (0, 0, 0) |

Table 1. Comparison of various reference systems

Notice that in the mobile reference system, D denotes the radial distance of the MRP from the camera, and ζ and η denote the horizontal and vertical angular extents from the center of image to the position of image that the MRP is located (See Figure 7). For orientation angles, u, v, w denote the pitch, roll, azimuthal deviation between camera and MRP (See Figure 8).

Note that the global reference position of MRP is known. Hence, if we transform V1 to the MRP reference system, we can easily convert it to the global reference system.

In the following, we summarize the equations that transform V1 to the MRP coordinate system:

- 1. Rotate Y axis (roll angle): x1 = 0, y1 = D, z1 = 0
- 2. Rotate X axis (pitch angle): x2 = x1, y2 = y1 × cos(u - η), z2 = y1 × sin(u - η)
- 3. Rotate Z axis (azimuth angle): x3 = -y2 × sin(w - ζ), y3 = y2 × cos(w - ζ), z3 = z2
- 4. Change values order compatible to global reference system Taiwan area (northern/eastern Hemisphere): x = -x3, y = -y3, z = z3

## 4 Performance

### 4.1 Experiment Environment

Our hardware environment is the HTC One Android smartphone, which has a built-in camera, gyroscope, geomagnetic field sensors and accelerometers. Table 2 shows the specification of key hardware components that we utilized in this research. Of course, our software can be deployed not only to HTC One but also to any of the Android devices.

Our experimental OS is Android version 4.1.2. The software is developed under The Eclipse IDE with The Android Developer Tools (ADT) plugin [15]. ZXing [16] is chosen as our QR-code decoding library.

| Name | Specification |
|---|---|
| Camera | Max Picture Size: 2688 × 1520 Max Video Size: 1920 × 1088 Horizontal View Angle: 69.6 Vertical View Angle: 43 |
| Magnetic | Vendor: Asahi Kasei Microdevices Model: AK8963 3-axis Magnetic field sensor |
| Accelerometer | Vendor: BOSCH Model: MBA250 3-axis Accelerometer |
| Gyroscope | Vendor: ST Group Ltd. Model: R3GD20 Gyroscope sensor |

Table 2. Key hardware components used in our visual-based positioning system.
