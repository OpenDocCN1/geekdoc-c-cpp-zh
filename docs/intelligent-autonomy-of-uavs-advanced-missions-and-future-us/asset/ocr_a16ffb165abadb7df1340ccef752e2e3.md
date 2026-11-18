Hence, UAV photography has characteristics of both traditional aerial photography and terrestrial photography, and should be applicable to both types of imagery. To manage a complete video delivery in autonomy, mission preparation to the delivery of a finished film should

+   1. Analyze a film application,
+   2. Recall the legal aspects of shooting,
+   3. Achieve artistic plans with UAV,
+   4. Make a video frame with UAV,
+   5. Propose shooting movements adapted to the order, the situation/location shooting,
+   6. Produce images in accordance with customer demand,
+   7. Identify and understand the influence of the conditions of shooting images (wind, light, turbulence, trajectory), and
+   8. Select relevant framing axes following situations.

# Photogrammetry with UAV

The temporal resolution of UAV imagery is superior to imagery collected by satellite and conventional aerial photography platforms which are restricted due to limitations in the availability of aircraft, weather, and satellite orbits. Due to the small footprint of UAV imagery, automated techniques must be developed to geometrically rectify and mosaic the imagery such that larger areas can be monitored. The technique for geometric correction and mosaicking of UAV photography using feature matching and structure from motion (SfM) photogrammetry techniques can be used. Currently, the combination of a small UAV equipped with a high-definition camera and a free SfM-photogrammetry software can produce virtual 3-D objects that are suitable for visualization or 3-D printing. SfM photogrammetry requires generally expensive survey equipment (e.g., real time kinematic global positioning system (RTK-GPS) or total station) to provide accurate and precise real-world map coordinates of objects in the scene.

Direct georeferencing (DG) refers to a method where the photogrammetric solution is determined with precise and accurate knowledge of the camera position and orientation at the time of image acquisition. This methodology is routinely used in the case of full-sized airborne photography and LiDAR surveys (without the camera calibration requirement) [11]. Images are processed to create 3-D point clouds, initially in an arbitrary model space. The point clouds are transformed into a real-world coordinate system using either a direct geo-referencing technique that uses estimated camera positions or via a ground control point (GCP) technique that uses automatically identified ground control points within the point cloud. The point cloud is then used to generate a digital terrain model (DTM) required for rectification of the