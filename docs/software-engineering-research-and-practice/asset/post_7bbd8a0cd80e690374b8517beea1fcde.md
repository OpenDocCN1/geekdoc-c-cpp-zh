
spreading information on Japanese traditional craft arts abroad and also casting the tours for foreigners to experience Japanese traditional craft arts at the same time. In this way, the policies targets to deliver Japanese various contents to the foreign countries and encourage foreign people to come to Japan.

In “Relaxation of the visa acquisition for Middle Eastern countries”, relaxation of the acquisition of the visa is carried out for Middle Eastern countries such as Indonesia, Philippines, Vietnam and China.

By these sightseeing policies, the current Japanese sightseeing competitiveness becomes the high rank of the ninth in the world [2]. In 2020, “Tokyo Olympics” will be held. From these, the sudden increase in number of foreign tourists and travelers are expected in the future.

## 2 Purpose

Current Japanese travel and tourism competitiveness is a high rank of the ninth in the world. However, a problem is still left in the Japanese sightseeing situation. It is a problem with the information environment on sightseeing spots and with the stores in Japan. For example, there are not so many places with a foreign language correspondence. Of course, there are a lot of stores with the foreign language correspondence, but the stores with no foreign language correspondence still exist. In addition, there are few places where the credit card payment is possible, and the credit card payment is a basic means of payment in the foreign countries. Furthermore, the traffic such as the subway or the buses in Tokyo is complicated and hard to understand. Regarding sightseeing of Japan, these problems are left. However, it is difficult for the foreign tourists and travelers who don’t know much about Japan to accept those problems without stress. Of course, it is difficult for them to find the places which are other than famous sightseeing spots and stores on the guidebook.

These days, most of foreign tourists and travelers are interested in Japanese local spots more than Japanese famous sightseeing spots. However, it is not easy to find those places. The tourists and travelers can use websites for Japanese sightseeing information, but they are just digitized version of the guidebooks basically. To increase the number of the tourists and travelers to Japan, visits to the places other than sightseeing spots on the guidebooks are indispensable.

Therefore we thought if there was any way to solve this kind of problem by a casual tool, which is other than Japanese policies, and enables casual tourists and travelers to come to Japan more. And we devised “Multiple sightseeing spots scheduling system based on inversed operation method” that enabled a guidance of new sightseeing to suggest in this research.

## 3 Purpose

In this research, we have proposed and created the prototype of “Multiple sightseeing spots scheduling system based on inversed operation method” enabling guidance for new type of sightseeing. This application consists of the following five components.

- Settings for the “current place” and the “place to return”
- Settings for time to return
- Selection from “sightseeing categories”
- A list of sightseeing information
- Use or disuse of the credit card payment

In this chapter these five components are described in detail.

### 3.1 Setting for the “Current Place” and the “Place to Return”

This application requires the user to set the current place and the place to return, unlike common sightseeing applications. From the current place and the place to return, the application determines some range of the tourist route or sightseeing plan to suggest.

### 3.2 Setting for Time to Return

The common sightseeing applications display time required to the destination on the search results. But, for the application of this research, the user needs to set “time to return”. Using the settings, the system suggests possible tourist route and sightseeing plan by calculating time allowance available for sightseeing from current time to “time to return”.

### 3.3 Selection from “Sightseeing Categories”

For the common sightseeing applications, the user inputs a destination and searches routes to the destination. But for this application, the user decides a sightseeing place to go by selecting “sightseeing categories” without setting the destination. In this application, we set “sightseeing categories” such as table 1

Table 1. List of “Sightseeing Categories”

| Tourist spot | Cafe | Temples Shrines |
| Museum | Japanese sweet | History |
| Aquarium | Japanese food | Souvenir |
| Archives Center | Western food | Garden |
| Art Museum | Chinese food | Park |
| Memorial Hall | Traditional Craft | |

In this application, using this “sightseeing categories”, the system shows appropriate sightseeing spots for “sightseeing categories” from the area determined by calculation based on the current place, the place to return, and time to return.

### 3.4 List of Sightseeing Information

This application displays information on the suggested sightseeing spots as well as the suggestions of the tourist route and the sightseeing plan. For this application, we made a list of sightseeing information to be viewed by the user. In that list of sightseeing information, we list information on table 2.

Table 2. List of Sightseeing Information

| Sightseeing Categories | Store Name | Address | Opening Hours | TEL |
|---|---|---|---|---|
| Regular Closing Day | Need Time | Need Money | Use or Disuse Credit Card payment | |

The users choose sightseeing spots using “sightseeing categories” from this sightseeing information. By the search results of this application, the use of the system can read sightseeing information from the search results.

### 3.5 “Use or Disuse of the Credit Card Payment”

One of the target of development of the application in this research aims to enable foreign tourists and travelers to do sightseeing without stress. To solve the problem, the users can choose use/disuse of “credit card payment” when searching a tourist route. The system excludes the sightseeing spots and stores the credit card payment is unavailable from the results and it can suggest a more comfortable tourist route and sightseeing plan.

With these five components, first, the system “calculates a range from the current place and the place to return”. Second, it “calculates time allowance for sightseeing by back calculation from time to return”. At last, it “searches appropriate sightseeing spots for the specified sightseeing categories”. That is how the system suggests possible tourist route and sightseeing plan in specified time.

## 4 Example of Operation Method “Multiple Sightseeing Spots Scheduling System”

In this chapter, an operation method of “Multiple sightseeing spots scheduling system” is described.

### 4.1 Setting for the Current Place, the Place to Return, and Time to Return

In this application, firstly, the users input a current place and a place to return. User input a current place as a starting point and a place to return into “current place” and “place to return” columns of the input form in figure 1. In the former prototype system, “current place” was specified only by the station. However, the current system enables guidance using GPS by the “Current place” input in the “Present place” column. Also, the users are required to input “Time to return” into the “Present place” column. For example, in the case of a plan to return to Tokyo Station at 18:00, the user inputs “1800” in the column. From this, the application calculates time from “present time” to “time to return” by back calculation and suggests a tourist route and sightseeing plan in specified time.

An example of these operations is indicated in figure 1.

![](img/c6b1bfa9df48bd78e0ae00d345623c12_243_0.png)

Fig. 1 Settings for Current Place, Return Place, and Time to Return

### 4.2 Selection from “Sightseeing Categories”

In this application, the user sets “sightseeing categories” that is connected with “list of sightseeing information”. The system suggests appropriate sightseeing spots for “sightseeing categories” by this selection. Also the user can set plural “sightseeing categories” and can suggest a tourist route and a sightseeing plan to the multiple sightseeing spots.

![](img/c6b1bfa9df48bd78e0ae00d345623c12_243_1.png)

Fig. 2 Selection from “Sightseeing Categories”
