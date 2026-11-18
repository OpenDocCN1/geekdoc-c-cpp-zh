update rate (the course outline and the course timetable) and high update rate (the course news and grades). In following sub-sections, we will discuss three scenarios for illustrating the differences between the cases with CARSD and without CARSD for different wireless network conditions, including stable network, unstable network, and no network access.

# ## 2.1.1 Scenario 1: Stable Network

**Without CARSD:** The user uses the CIS system at home to confirm the Software Engineering course information tomorrow. When the user browses the information page, the user has to wait CIS to fetch the relevant information (outline, news and grade) through RESTful services.

**With CARSD:** The user uses CARSD-enabled CIS at home to browse the Software Engineering (SE) course information tomorrow. After the user browses the outline of SE course, CARSD checks the network status actively. If the network status is stable, CARSD starts to prefetch the news of SE course and the grade information for this user. When the user switches the UI to the news or grade page, CARSD checks the TTL (time to live) of cache to confirm validity and quickly shows valid service data on the screen.

In this scenario, the benefit is that CARSD can effectively utilize the extra bandwidth and reduce the latency.

# ## 2.1.2 Scenario 2: Unstable Network

**Without CARSD:** The user does not have personal wireless network, such as 3G, WiMax, or LTE (Long Term Evolution), at school, so the user must use the low-speed public Wi-Fi network provided by the school. When the user uses the CIS system to browse course information, such as news or grade, the browsing is always interrupted by the unstable or low-speed network status.

**With CARSD:** When the user uses CARSD-enabled CIS in unstable network environment, CARSD can use the cache to render information as usual. The user may use CIS just like in the stable and high-speed network environment. We expect that CARSD will not perform prefetch in this condition since the network bandwidth is low.

The advantage illustrated by this scenario is that CARSD can save both the network bandwidth and the response time of RESTful service invocation.

# ## 2.1.3 Scenario 3: Non-network

**Without CARSD:** The user wants to read the course news posted today. If the user finds that there is no available wireless network, the user can only abandon the browsing.

**With CARSD:** When the user browses any online information in the CARSD-enabled CIS, but without wireless network access, the CARSD actively translates the request message into the NDEF (NFC Data Exchange Format) message. Then the user can seek help from nearby users and receive cached service responses from another user via NFC (Near Field Communication).