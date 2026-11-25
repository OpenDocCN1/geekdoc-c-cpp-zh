```
{% endblock %}
```

# Now create a view for 'date2.html'

```
#views.py
def d2(request):
    calc=2*2
    now=datetime.datetime.now()
    t=get_template('date2.html')
    html=t.render(Context({'thedate': now, 'mcalc':calc}))
    return HttpResponse(html)
```

```
#urls.py
from fooblah.views import d2
url(r'^dt/$',d2),
```

Let's modify the root URL and have it point to index.html. Don't forget to create the index.html inside the Django_templates directory. You will also need to import a new library called render_to_response.

```
#views.py
from django.shortcuts import render_to_response
def newroot(request):
    #return HttpResponse("oh wow")
    return render_to_response("index.html")
```

# 13.1.7 Admin screen

The 'admin' screen is essentially empty because we have not added any models (databases). To pave the way for the management of 'flatpages', add the following to settings.py. In most instances these are default settings already in place.

```
#settings.py
INSTALLED_APPS=(
    'django.contrib.admin',
```

Also make sure DATABASE_ENGINE and _NAME is set:

```
DATABASE_ENGINE = 'sqlite3'
DATABASE_NAME = 'whatever.db' , now run: python manage.py migrate
```

It will execute the following lines:

```
Applying contenttypes.0001_initial...OK
Applying auth.0001_initial...OK
```