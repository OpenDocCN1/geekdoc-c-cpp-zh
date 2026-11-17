```
import mechanize, cookielib, random
class anonBrowser(mechanize.Browser):
    def __init__(self, proxies = [], user_agents = []):
        mechanize.Browser.__init__(self)
        self.set_handle_robots(False)
        self.proxies = proxies
        self.user_agents = user_agents + ["Mozilla/4.0", \\
        'FireFox/6.01', "ExactSearch", "Nokia7110/1.0"]
        self.cookie_jar = cookielib.LWPCookieJar()
        self.set_cookiejar(self.cookie_jar)
        self.anonymize()
    def clear_cookies(self):
        self.cookie_jar = cookielib.LWPCookieJar()
        self.set_cookiejar(self.cookie_jar)
    def change_user_agent(self):
        index = random.randrange(0, len(self.user_agents))
        self.addheaders = [("User-agent", \\
        (self.user_agents[index]))]
    def change_proxy(self):
        if self.proxies:
            index = random.randrange(0, len(self.proxies))
            self.set_proxies({'http': self.proxies[index]})
    def change_proxy(self):
        if self.proxies:
            index = random.randrange(0, len(self.proxies))
            self.set_proxies({'http': self.proxies[index]})
    def anonymize(self, sleep = False):
        self.clear_cookies()
        self.change_user_agent()
        self.change_proxy()
        if sleep:
            time.sleep(60)
```

This class now contains user-agents list, as will as proxy server list that you may want to use when you browse. It also contains the functions that you were able to create earlier, which you can call individually or all at once using the anonymize function. The anonymize function will also allow you to select the option to wait for 60 seconds which will increase the time of requests that you send. While this will not change anything in the information that you submit to the website, this step will decrease the chance that the websites that you are visiting will recognize that the information being sent to them comes from a single source. You will also notice that the file anonBrowser.py includes this class, and should be saved in a local directory containing scripts that will call it.

Now, you can write a script where you can use the class that you have just created. In this example, you will be entering votes for an online competition on the website kittenwar.com where you have to vote for kittens based on their cuteness. Because the votes on the website will be tabulated according to a user's session, you will need to have unique visits to the website in