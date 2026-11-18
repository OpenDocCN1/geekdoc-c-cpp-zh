
Finally, a comparison of the previous work and the smart plant presented in this paper is given in Table 2. There are three famous products available on market including Parrot flower power, Click and Grow, Niwa.

### Table 2. Functionality Comparison of famous smart plants and the proposal

| Function | Parrot flower power [18] | Click and Grow [19] | Niwa [20] | The proposed smart plant |
| :--- | :--- | :--- | :--- | :--- |
| Environment | Open space | Open space | Chamber | Open space |
| Soil moisture alert | Yes | Yes | Yes | Yes |
| Temperature alert | Yes | Yes | Yes | Yes |
| Sunshine-hour counting | No | No | LED Lamp control | Yes |
| User-Interface Design | APP-style control console | LED lighting | APP-style control console | Pet-like APP |

Parrot flower power (PFP) is a kind of smart plant in an open space. User can remotely use smartphone to monitor the plant growth and its environment. Its user interface is designed as a control panel, rather than a pet-like UI. Besides, PFP does not count the sunshine-hour of a plant. That is not enough for herb nursery. Although Click and Grow (CaG) focuses on smart herb garden, the sunshine-hour detection has not been considered. CaG only controls the watering of plants. UI design is also not sufficient because there is only a LED to alert the system state. That cannot provide a sufficient interaction between user and plants. Niwa is a chamber with controlled watering, lighting, temperature and humidity. That is automatic-controlled environment for plant-growth. The user-plant interaction is less due to full-automation.

## 5 Conclusion

In this paper, we present a new human-machine interaction between user and plant. The HMI scheme is composed of an Arduino board, four sensors, smartphone and its APP. The developed plant pot, called as smart plant, can guide user to raise the plant through APP-based interaction. The plant will be a pet for users to find the user, to call user, to ask for watering and to ask for moving toward to more sunshine or moving away from sunshine. More fun could be found in the interaction with the plant. We hope the developed smart plant to heal people in mental.

## Acknowledgement

The authors would like to thank the support from Ministry of Sciences and Technology, Taiwan under the grant MOST 103-2221-E-151-041. Besides, this study is conducted under the “Online and Offline integrated Smart Commerce Platform (1/4) Project (103-EC-17-A-24-0802)” of the Institute for Information Industry which is subsidized by the Ministry of Economy Affairs of the Republic of China.

## References

- 1. Hoshi, T., T. Sasaki, H. Tsutsu, T. Watanabe and F. Tagawa. 2000. A daily harvest prediction model of cherry tomatoes by mining from past aging data using topological case-based modeling. Computer and Electronics in Agriculture 29: 149-160.
- 2. Kouno, T. K. Roy, T. Machida, S. Morizumi and S. Ninomiya. 2000. Visible agriculture by FARMWEB, an advanced Web based farming database system - In case of acquiring three dimensional (3D) images of melon fruit. Agricultural Information Research 9: 1-14.
- 3. Laurenson, M., A. Otuka and S. Ninomiya. 2002. Developing agricultural models using MetBroker mediation software. J. Agric. Meteorol. 58: 1-9.
- 4. Hirajuki, M., Fukatsu, T., Hao Mingli, Kiura, T., Watanabe, T., Ninomiya, S., 2005. A wireless sensor network with Field-Monitoring Servers and MetBroker in paddy fields. Rice is life: scientific perspectives for the 21st century Proceedings of the World Rice Research Conference held in Tsukuba, Japan, 4-7 November 2004: 568-570
- 5. Maru, et al. 2009. "Information and Communication Technologies Ways to Mobilize and Transform Agricultural Science for Development," presented at the Transforming Agriculture Science, Research and Technology Generation at Science Forum, Wageningen, 2009.
- 6. Stienen, et al., "How ICT can make a difference in agricultural livelihoods," presented at the International Institute for Communication and Development (IICD), 2007.
- 7. J. Glendinning and P. F. Ficarelli. 2012. "The Relevance of Content in ICT Initiatives in Indian Agriculture" presented at the IPPR Discussion.
- 8. Ulrich, R. S., 1999. Effects of gardens on health outcomes: theory and research. In: Marcus, C. C., Barnes, M.(Eds.), Healing Gardens: Therapeutic Benefits and Design Recommendations. In: Marcus, C. C., Barnes, M.(Eds.), Healing Gardens: Therapeutic Benefits and Design Recommendations, Wiley.
- 9. B.C. Wolverton, Anne Johnson, and Keith Bounds, 1989, "Interior Landscape Plants for Indoor Air Pollution Abatement," Final Report", National Aeronautics and Space Administration, NASA-TM-101760, John C. Stennis Space Center, Stennis Space Center.
- 10. E.J. Van Henten, J. Bontsema, B.A.J. Van Tuijl, I.J.G. Kooten, J. Meuleman, J. Bontsema and E.A. Van Os, 2002, "An Autonomous Robot for Harvesting Cucumbers in Greenhouses", Autonomous Robots, Vol. 13, Issue 3.
- 11. Kevin Sikoski, 2003, "Thesis- A Robotic PlantCare System", University of Washington, Intel Research.
- 12. Ayumi Kawakami, Koji Tsukada, Keisuke Kambara and Itiro Siio, 2011, "PotPet: Pet-like Flowerpot Robot", Tangible and Embedded Interaction 2011, Pages 263-264 ACM New York, NY, USA.
- 13. Muñoz-Carpena Rafael and Michael D. Dukes, 2005, "Automatic Irrigation Based on Soil Moisture for Vegetable Crops", Applied Engineering in Agriculture.
- 14. Ragheed Attia, Tahar Bourtraa and Abdelah Akhkha, 2011, "Smart Irrigation System for Wheat in Saudi Arabia Using Wireless Sensors Network Technology", International Journal of Water Resources and Arid Environments Vol. 1, No. 6, pp. 478-482.
- 15. Constantinos Marios Angelopoulos, Sotiris Nikoleskas, Georgios Constantinos Theofanopoulos, 2011, "A Smart System for Garden Watering using Wireless Sensor Networks", MobiWa’11 Proceedings of the 9th ACM international symposium on Mobility management and wireless access, pp. 167-170.
- 16. DHT11, available at http://www.arduino.cc/
- 17. DHT11, available at http://www.adafruit.com/product/386
- 18. Parrot flower power, available at http://www.parrot.com/usa/
- 19. Click and Grow, available at http://www.clickandgrow.com/
- 20. Niwa, available at https://www.kickstarter.com/projects/435284672/niwa-the-worlds-first-smartphone-controlled-growin

## A Vision-based Virtual Keyboard Design

Shihu-Ku Weng, Chaur-Heh Hsieh, You-Zen Chu
Department of Information Engineering, Chung Cheng Institute of Technology, National Defense University, Taiwan. skw@ndu.edu.tw
Department of Computer and Communication Engineering, Ming Chuan University

Abstract. This paper intends to use image processing technology to develop the vision-based virtual keyboard. The proposed system uses a camera, a paper panel keyboard and the detection of user’s hand gestures on the paper keyboard to achieve the input operation. The camera captures and analyzes the behavior of the user’s hand gestures, which is a new noncontact input method. The experimental results show that the system is robust enough.

Keywords: Man-machine Interactive Interface, Vision-based virtual Keyboard, Hand Gestures

### 1. Introduction

The information and communication technology (ICT) is progressing so fast that the computer and handheld devices are powerful more and more. Although the devices are designed with many powerful functions, the most of input interfaces are still keyboard, mouse or remote controller. The design of user friendly interactive interface for information and communication devices has become the main stream. In 2009, the Microsoft’s Natal project [1] set up the gesture and motion control as the natural user interface of next generation. For the improvement of user interface, several big ICT device and intelligent car manufacturers, for example, Intel, ARM, Google, Apple, Samsung, LG, Ford, etc.[2,3], are involving in the research of input methods. The gesture recognition technique is one of the best options. Especially, the gesture recognition algorithms by computer vision techniques are very natural and useful for users when they are inconvenient or difficult to touch the input devices. For the IT devices in the public use, the gesture detection technology which is a non-contact input method is good for the public hygiene problems. In this situation, the gesture detection as the input method is a right time to replace the physical devices.

In this paper, a vision-based virtual keyboard is implemented. The vision-based virtual keyboard system consists of camera, gesture recognition algorithms and a paper panel printed 26 English alphabetic letters on it. This proposed system is very intuitive and convenient input method to be used in the handheld and computer system.
