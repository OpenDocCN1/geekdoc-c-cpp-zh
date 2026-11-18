![](bbox=[0.126, 0.083, 0.545, 0.326])

Fig 5. Requests from clients (image processing tasks) are redirected to master and slaves by proxy server to achieve the goal of load balancing

# 3 Results

A preliminary experiment on Frame Analysis/Sequence Analysis and Recog/Catalogue modules using 1008 cores in hybrid nodes of VM group and HPC supercluster was conducted. Approximately one third of videos have been analyzed at a rate of 500 videos/hours. The results of analysis is also fruitful, Frame Analysis module detected about 4.1x107 fish objects with 79% accuracy, and recognition module positively identified 23 species from the detected objects.

The prototyping system was presented to marine biologists at a joint biological and ICT workshop. Positive responds from marine biologists of the system is helpful as supplement to field survey experiments. Fig.6 showed some snapshots of experiment results.

# 4 Future Work

This study achieved the goal of building a cloud infrastructure which can support large scale video data analysis. The system is proved to have practical application after the trials of experts in the field of marine fish after the trial. Based on this architecture, we can extend the application to other long-term video monitoring systems, such as security surveillance systems in public areas, to reduce the emergency response time.

Acknowledgments. This research was funded by the Taiwan Ministry of Science and Technology (previous National Science Council, grant NSC100-2953-I-492-001) and