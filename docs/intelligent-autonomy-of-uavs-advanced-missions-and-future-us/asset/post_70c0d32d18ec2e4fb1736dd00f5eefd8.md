
- (d) situation awareness

## 2. Human independence:

- (a) interaction time percentage, planning time percentage
- (b) UAV communication initiation
- (c) interaction levels
- (d) workload/skill levels

## 3. Environmental complexity

- (a) static;
- (b) dynamic: object frequency/density/types;
- (c) urban, rural;
- (d) operational: weather, landforms, mapping, threats, etc.

### 2.6.1 Methodology

UAV missions in general can be divided into planning, management, and re-planning segments to identify functions that will be assumed by human operators. For example, UAV mission segments can comprise the following tasks:

- 1. Mission planning implies the use of a scheduling mechanism to plan health and status reports, threat area and no-fly zone information to designate the area of deployment, and a decision support mechanism to designate loiter locations;

- 2. Mission management implies the use of indicators to monitor the health, status and progress of a UAV;

- 3. Mission re-planning implies the use of path planning to re-designate deployment areas.

Given these tasks, UAV missions require human operators to supervise mission planning, and to monitor the health and status of UAVs.

### 2.6.1.1 Photography with UAV

UAV imagery differs from conventional aerial photography in a number of important ways [84]:

- 1. Flight and camera configurations are often arbitrary.

- 2. Flying height is low in relation to the height of objects on the ground, resulting in significant perspective distortions.

- 3. There is a big variation in the amount of image overlap and the rotation angles between images.

Hence, UAV photography has characteristics of both traditional aerial photography and terrestrial photography, and should be applicable to both types of imagery. To manage a complete video delivery in autonomy, mission preparation to the delivery of a finished film should

- 1. Analyze a film application,
- 2. Recall the legal aspects of shooting,
- 3. Achieve artistic plans with UAV,
- 4. Make a video frame with UAV,
- 5. Propose shooting movements adapted to the order, the situation/location shooting,
- 6. Produce images in accordance with customer demand,
- 7. Identify and understand the influence of the conditions of shooting images (wind, light, turbulence, trajectory), and
- 8. Select relevant framing axes following situations.

## Photogrammetry with UAV

The temporal resolution of UAV imagery is superior to imagery collected by satellite and conventional aerial photography platforms which are restricted due to limitations in the availability of aircraft, weather, and satellite orbits. Due to the small footprint of UAV imagery, automated techniques must be developed to geometrically rectify and mosaic the imagery such that larger areas can be monitored. The technique for geometric correction and mosaicking of UAV photography using feature matching and structure from motion (SfM) photogrammetry techniques can be used. Currently, the combination of a small UAV equipped with a high-definition camera and a free SfM-photogrammetry software can produce virtual 3-D objects that are suitable for visualization or 3-D printing. SfM photogrammetry requires generally expensive survey equipment (e.g., real time kinematic global positioning system (RTK-GPS) or total station) to provide accurate and precise real-world map coordinates of objects in the scene.

Direct georeferencing (DG) refers to a method where the photogrammetric solution is determined with precise and accurate knowledge of the camera position and orientation at the time of image acquisition. This methodology is routinely used in the case of full-sized airborne photography and LiDAR surveys (without the camera calibration requirement) [11]. Images are processed to create 3-D point clouds, initially in an arbitrary model space. The point clouds are transformed into a real-world coordinate system using either a direct geo-referencing technique that uses estimated camera positions or via a ground control point (GCP) technique that uses automatically identified ground control points within the point cloud. The point cloud is then used to generate a digital terrain model (DTM) required for rectification of the images. Subsequent geo-referenced images are then joined together to form a mosaic of the study area. The impacts can be split into two categories [1]:

- 1. The first category includes the main environmental concerns that are known for conventional aircraft, such as emissions/pollution, noise, and third party risk (TPR). Emissions may be less of concern as the UAVs are smaller than conventional aircraft. TPR concerns the safety of the people on the ground who are involuntarily exposed to an aircraft accident. By definition, people who are on board of an aircraft (aircrew and passengers) and people who work within an airfield are considered as first party and second party, respectively.

- 2. The second category relates to concerns that may gradually become important such as light pollution in case of night operations, privacy and effects on the biotope. The impact on society is still not clear and requires further analysis to study the real impact.

The most important objectives are

- 1. Learn automatic flight techniques to collect data and geo-referenced images;

- 2. Make photo recorded with UAV;

- 3. Understand and process the images collected for analysis;

- 4. Recall the legal aspects of the visible spectrum;

- 5. Make a practical case of photogrammetry with UAV on website;

- 6. Prepare mission;

- 7. Select and calibrate the camera;

- 8. Conduct surveys with UAV from precise specifications;

- 9. Set automatic flight plan based on measurement needs;

- 10. Perform automatic flight;

- 11. Control measurement and emergency situations.

A typical feature, for instance, of mission plans for UAS photogrammetry is the large forward and cross overlap to compensate for aircraft instability. One feature of mission management is to accommodate flight plans to the actual wind conditions of the mission area at the time of mission execution. Mission planning and real-time mission management sub-systems are the key to a competitive exploitation of UAS for photogrammetry and remote sensing. An autopilot usually includes its navigation system. An orientation system (OS), depending on the requirements, usually includes a mapping-grade or geodetic-grade set of sensors. The cm-level positioning can be achieved and both direct and indirect sensor orientation are possible. Automatic image matching is also applicable to irregular UAS blocks, as well as the structure from motion approach. Digital surface models (DSM) and orthophotos are the two main mapping products of UAS [19].

## Coastal erosion monitoring with UAV

For coastal areas, the complex geographical attributes, the vast coasts, as well as the increasing interest for activities in even remote off-shore locations, have raised the challenges for the marine environment protection and for a sustainable management. A detailed example is given for coastal erosion monitoring in [61]. In order to develop the most efficient method for UAV-based digital elevation modeling, the overall method is divided into four distinct categories:

- 1. Mission planning involves combining all aspects of the project and ensuring that every goal will be met and planned for. These aspects include obtaining usable resolution images, adequate image coverage, sufficient images for data processing, and precise GPS coordinates. It utilizes principles of photogrammetry such as Nadir, angle of incidence, ground resolution, etc. In digital elevation modeling (DEM) generation, Z-value accuracy can be the most important factor and is generally two to three times less accurate than the X- and Y- values obtained by the same GPS. This margin of error must be accounted for when designing a mission. The quality and accuracy of the GPS equipment is a priority because, while the structure from motion software is accurate and will correctly place points according to the scale assigned, the model still relies upon ground control points generated by the user and the GPS equipment.

- 2. Site preparation is based upon methods in both remote sensing and DEM. These methods include the use of ground control points and preliminary surveys. It also entails planning flight paths that are appropriate to the site and conditions. A layout is developed for ground control points, checking the accuracy of the satellite image used for mission planning, ensuring no obstacles are in the path of the UAV. Environmental conditions are evaluated to determine if a flight can be safely undertaken. Site preparation is perhaps the most important step because the DEM and orthophotos depend on the proper placement of the ground control points. The minimum requirements for ground control point placement must be achieved.

- 3. Flight operations may rely on methods developed and practiced by the hobbyist community such as open-source software.

- 4. Data processing relies upon resource-intensive computing and highly automated scripts in order to take the images obtained during flight operations and translate the data into a 3-D digital elevation model.
