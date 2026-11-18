
parameters. And, the data contains all necessary information to make predictions without referring to general hypotheses or rules. From the perspective of Fourth Paradigm described above, it belongs to the category of data-intensive computing, or the latest buzzword in information technology — Big Data.

On the southernmost tip of Taiwan, Kenting National Park is known for its dazzling coral reefs and the richness of biodiversity in the reef community. In collaboration with the marine biologists from the Museum of Marine Biology Aquarium (NMMBA) and ICT specialists from National High-performance Computing and Networking (NCHC), 9 underwater cameras, feature with resolution of 640x480, were deployed 10m deep under sea to record lives of reef ecosystem [2][3]. The archive of raw video has accumulated 700+K video clips from 2004 to 2013, and size up to 50+ Terabytes. Fig. 1 shows a snapshot of such video clips.

![](img/207b1156b3e1975e9436d1783250becc_1360_0.png)

Fig. 1: A snapshot of underwater video clips

Given this huge amount of data, there is no way to extract useful information barely with human eyes. A collaborative research project, Fish4Knowledge [4], was then formed between Taiwan and European researchers to develop an intelligent Information Management System which target on solving the problem of extracting information from large volume of video data and presenting knowledge in the way to answer scientific questions.

### 1.1 The Fish4Knowledge Project

Video data are usable for environmental study but is tedious to analyze (for both raw video analysis and abstraction over massive sets of observations). Fish4Knowledge project is a cross continents, multidisciplinary collaboration project. The project use live video feeds from 9 underwater cameras as a test-bed for investigating more generally applicable methods for capture, storage, analysis and querying of multiple video streams. The scientific interest is to detect fish objects from these videos and to recognize the detected fishes from the known species found in the sea area.

As a practical framework for focusing and integrating research into issues of intelligent information management, this project investigated methods for a combination of computer vision, semantic web, database storage and query and workflow methods can be used to extract useful information and make it accessible to non-programming scientists. Fig.2 shows a conceptual architecture diagram of the designed system.

![](img/207b1156b3e1975e9436d1783250becc_1361_0.png)

Fig.2. Conceptual architecture diagram of Fish4Knowledge System

As illustrated in the diagram, the center of system consisted of three data repositories: the Videos repository stores raw videos that captured from underwater cameras, the MetaData repository stores extracted object information, such as bounding boxes of objects, tracking trajectories of the objects, etc., and LiveData repository is for real-time video streams which pass through analysis modules for logs of camera status, such as broken camera, unpassable signal, etc., and inform administrator to respond to the status in time. The video capturing system are built and maintained by NCHC.

On the left hand side are the video processing modules: Frame Analysis, Frame Sequence, and Recog/Catalogue [5]. Frame Analysis module responsible for extracting fish objects from raw video and storing the object information into MetaData repository; Sequence Analysis to track the fish object and store the trajectories to MetaData repository. These two modules were developed by research team from U. of Catania, Italy, leads by prof. Daniela Giordano. The Recog/Catalogue module is responsible for identifying fish objects over known species and store the classification information into MetaData repository. This module was developed by research team from U. Edinburgh, UK, leads by prof. Robert B. Fisher. As the video were captured in real world, the big challenge to video analysis modules is how to extract meaningful information from ever changing scenes, such as the turbidity of water body, the floating sea grasses, lighting changes, etc.

On the right hand side shows the interactive user interface, users can ask their high level questions, such as 'How many fish A show in past n month', through the interface. Underneath the interface is a semantic agent which will translate the question into query language and query over MetaData repository. If the information in MetaData is not enough to answer the question, a workflow agent is activated to compose a new analysis task. The interactive user interface is developed by research team from Centrum Wiskunde & Informatica, Netherlands, leads by Dr. Lynda Hardman, the workflow module was developed by the research team from U. Edinburgh, UK, leads by Prof. Jessica Yun-Hei Chen-Burger.

As to the supporting infrastructure for the integrated system, it requires flexibility in both computing and storage resources. NCHC, Taiwan team, leads by Dr. Fang-Pang Lin, was responsible for developing of such an infrastructure that can support large scale video processing and knowledge presentation. In this paper, we focus on reporting the building of such a flexible infrastructure. The article is organized as following: section 2 describes the cloud computing platform, section 3 demonstrates the implementation results, and section 4 discusses possible future applications.

## 2 The Cloud Infrastructure

The Fish4Knowledge system requires a massive storage system, which can accommodate Videos and MetaData repositories, and high performance computing facility which can execute analysis tasks effectively. In our design, we adapted Infrastructure-as-a-Service (IaaS) model of cloud computing, storage and computing resources are consolidated in one single access framework. Fig.3 shows the conceptual IaaS model framework.

### 2.1 Storage Resource

The three existing storage sites, located in Hsinchu, Taichung, and Tainan, are connected to the Taiwan Advanced Research & Education Network (TWAREN). This forms the Virtual Private LAN Service Network (VPLS), creating a cloud storage

![](img/207b1156b3e1975e9436d1783250becc_1363_0.png)

Fig.3. The conceptual architecture of cloud computing platform

platform across the three sites. Within the distributed data storage environment, we have designed several failure groups and quorum nodes to avoid the single point of failure (SPOF) issue as well as to increase its overall service performance. Additionally, with the real-time data replication function, a minimum of two copies of the data are stored at the three sites at any given time. The file system also periodically creates snapshots of the data to prevent it from being deleted abnormally or by natural disasters (e.g. earthquake, flood, etc.). These protection measures are adopted for the purpose of increasing the reliability and integrity of the stored data.

### 2.2 Computing Resource

The computing resource was composed of two sets of computing platforms to explore a variety of process execution flows. One is a VM group composed of 9 nodes of virtual machines and the other is a multi-core supercomputer, nicknamed Windrider. Windrider consists of 8 compute clusters and one large memory cluster, in total over 25,600 CPU cores, 73,728 GB memory, and 1,074 TB disk. The system offers an aggregate performance over 177 TFLOPS, is the most powerful computing facility in Taiwan at the moment. The VM platform is made up of 9 computing nodes – a 4+1 VM cluster, a master workflow control, and 3 other computing nodes.

Given VM group and supercomputer have different resource schedulers, an interface to bridge the two schedulers is required so users can compose and submit jobs based on computation requirements without knowing the details of the schedulers. A middleware, Job Dispatcher, was developed to direct the workflow agent to submit jobs to the proper platform and tracks status.
