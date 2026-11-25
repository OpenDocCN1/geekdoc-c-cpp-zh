```
http://127.0.0.1:8000/
```

Changing ports or IP 's can be accomplished as follows: Before you run the command, you do need to know the IP address for your computer. Your IP address will be different than the one you see below.

```
python manage.py runserver 8080
```

```
python manage.py runserver 192.168.1.1:8000
```

# 13.1.3 Create a view

The next step is to create a view. Typically the name would be 'views.py', but it can be any name. The content of the file is what is important. In the 'fooblah' directory. Type the following command: python manage.py startapp blah

blah

Go into the “blah” directory and open views.py and add the following:

```
#views.py
from django.http import HttpResponse
def hello(request):
    return HttpResponse("My new web view")
```

Now open settings.py in “fooblah” directory and add “blah” to INSTALLED_APPS as follows:

```
INSTALLED_APPS = (
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'django.contrib.flatpages',
    'django.contrib.sites',
    'blah',
)
```

The next step is to edit urls.py in the “fooblah” directory.

```
#urls.py
from blah.views import hello
#add just below (r'^admin/' etc... don't forget comma ","
url("^hello/$", hello),
```

Note that we are matching "^hello' to function 'hello'. To see your page, open