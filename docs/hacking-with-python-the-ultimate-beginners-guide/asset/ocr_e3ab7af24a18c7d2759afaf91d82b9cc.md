```
1 import requests
2 from lxml import html
3
4 USERNAME = "*USERNAME*"
5 PASSWORD = "*PASSWORD*"
6
7 LOGIN_URL = "https://bitbucket.org/account/signin/next/"
8 URL = "https://bitbucket.org/dashboard/overview"
9
10 def main():
11     session_requests = requests.session()
12
13     # Get login csrf token
14     result = session_requests.get(LOGIN_URL)
15     tree = html.fromstring(result.text)
16     authenticity_token = list(set(tree.xpath("//input[@name='csrfmiddlewaretoken']/@value")))[0]
17
18     # Create payload
19     payload = {
20         "username": USERNAME,
21         "password": PASSWORD,
22         "csrfmiddlewaretoken": authenticity_token
23     }
24
25     # Perform login
26     result = session_requests.post(LOGIN_URL, data = payload, headers = dict(referer = LOGIN_URL))
27
28     # Scrape url
29     result = session_requests.get(URL, headers = dict(referer = URL))
30     tree = html.fromstring(result.content)
31     bucket_names = tree.xpath("//div[@class='repo-list--repo']/a/text()")
32
33     print(bucket_names)
34
35 if __name__ == "__main__":
36     main()
37
```

Save this as login_scraper.py and then run it on the interpreter prompt to get the credentials that you need.