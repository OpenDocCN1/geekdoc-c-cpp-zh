If only some of the websites are being upgraded for mobile device access due to cost reason, one can put a web proxy in front of the regular websites. This proxy would determine the type of device that is trying to access the website and then redirect it to either the original website (if the device is a laptop or personal computer) or to the mobile version of the website (if the device is a mobile one). The determination of the device can usually be made by the description of browser and user-agent that is included as standard headers in a web page request. This type of redirection mechanism has the benefit that more of the existing websites can be gradually made mobile-enabled over time in a seamless manner to the existing user set. The physical setup for this approach for backward compatibility is shown in Figure 13.4.

Another option for reducing the expense of website enablement for mobile applications is to introduce a proxy that transforms the content to be more suitable for mobile applications. This setup is shown in Figure 13.5. The transformation can be done by means of set of rules that are applied generically across several web pages or by writing specific code modules that are used for transforming content belonging to specific websites. When special code modules are written to do the transformation, these modules are sometimes referred to as microapplications.

![](bbox=[0.15, 0.5, 0.85, 0.7])

# FIGURE 13.4 Redirecting proxy for backward compatibility.

![](bbox=[0.15, 0.76, 0.85, 0.9])

# FIGURE 13.5 Transforming proxy for backward compatibility.