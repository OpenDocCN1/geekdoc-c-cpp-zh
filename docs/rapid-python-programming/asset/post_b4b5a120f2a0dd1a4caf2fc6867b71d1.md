
```json
{
  "Version": "2008-10-17",
  "Statement": [
    {
      "Sid": "AllowPublicRead",
      "Effect": "Allow",
      "Principal": {
        "AWS": "*"
      },
      "Action": "S3:GetObject",
      "Resource": "arn:aws:s3:::Mvda194s3/*"
    }
  ]
}
```

The configuration settings above are very weak with regards to security. This configuration is recommended for simple storage of images, audio files, and documents. If more security is needed, run the git commands above, then run "collectstatic". Notice that no changes were made to "CORS". Keep in mind that you have limited storage on Heroku. This is why I recommend learning to use AWS services.

- Admin

The django-admin is crazy powerful as you might have discovered playing around. You can easily create a site, build a model, and import data. An admin can begin data manipulation within minutes of creating the site using only the admin screen. You can also make easy adjustments to admin such as list_display=[] and search_fields=[], and pass the table values as a list of what you want to display or search

- Generic Views

Here is an extremely fast method of creating a db model, and a view to display your new data:

```python
# add to models.py
class Officer(models.Model):
    Officer = models.CharField(max_length=60)
    Name = models.CharField(max_length=60)
    Phone = models.CharField(max_length=60)
    email = models.CharField(max_length=60)
    upjewel = models.FileField(upload_to="images/")
    def __unicode__(self):
        return self.Officer
```

Also run the following: python manage.py makemigrations
python manage.py migrate

```python
# add to views.py
from django.views.generic import ListView
class listofficer(ListView):
    model = Officer
```

Depending on which model you put this under, it will look for that file in that directory example: The location of my file was found in:

```text
django_templates/blog/officer_list.html
```

You can check the log files for this and add the following to officer_list.html. This example uses the 'getbootstrap' jumbo theme

```html
{% extends "blogbase.html" %}
{% block content %}
<h3>Officers Of 2018</h3>
<ul>
{% for B in object_list %}
<li style="list-style:none;">
<img src="../media/{{B.upjewel}}" height="70" width="70" style="float:left;margin: 0 10px 0 0">
{{B.Officer}}: {{B.Name}}
<br>{{B.Phone}}
<br>{{B.Email}}
<br><br><br>
</li>
{% endfor %}
</ul>
{% endblock %}
```

Please notice the in-line CSS. This is not recommended best practice but I wanted to illustrate how simple it is to dress up the page and iterate the contents of the model() using object_list built in function for extracting objects from the model you created. Add the following to urls.py

```python
url(r"officers/", listofficer.as_view()),
# admin.py
from blog.models import Officer
class OfficerAdmin(admin.ModelAdmin):
    display_fields = ['officer']
admin.site.register(Officer, OfficerAdmin)
```

This model uses 'FileField' to upload images. You will also need to adjust 'urlpatterns' in 'url.py' to include the ability to add media files.

```python
# urls.py
from django.conf import settings
from django.conf.urls.static import static
urlpatterns = [
    url(r"officers/", listofficer.as_view()),
] + static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

Your 'urlpatterns' field might be very large so the only change you need to make is to append the +static(). You also need to edit 'settings.py' and add the following to the end of the file.

```text
MEDIA_ROOT='media'
MEDIA_URL='/media/'
```

Create a directory called 'media/images' in the root of your 'django' project to store your image files. Test first locally then 'git push' and test remotely. If you are not using AWS, the files will only be stored temporarily because Heroku's file system is ephemeral. The example above shows the admin screen with the ability to upload files.

## 1. REST Representation State Transfer

There are already many tools for REST API. Django has a Rest Framework API library or you can use the popular TastyPie library. Either way Django is inherently designed to be RESTful. These are the RESTful URL design tags to add , append, edit and delete objects in a RESTful application.

- http://localhost:8080/blog
- http://localhost:8080/blog/add
- http://localhost:8080/blog/1
- http://localhost:8080/blog/1/edit
- http://localhost:8080/blog/1/delete

This simple design is not always easy to do correctly. Even with a proven framework such as the Rest Framework API or TastyPie, the only thing missing from the above example is simplejson and some serialization or XML. Shown below are two examples illustrating how to utilize 'simplejson'.

```python
from django.http import JsonResponse
def blahview(request):
    data = {}
    return JsonResponse(data)
# and or serialize
# html = render_to_string("blah.html", data)
# serial_data = simplejson.dumps({"html": html})
# return HttpResponse(serial_data, mimetype="application/json")
```

So if you are in a bind, you can whip up your own implementation of REST or utilize a proper library (highly recommended).

## 15 UML

### 15.1 UML

Unified Modeling Language (UML) is a modeling language used in object-oriented software engineering. The standard was created by Object Management Group (OMG) a consortium that sets standards for distributed object-oriented systems and modeling programs and processes for model-based standards. UML has a visual set of models that construct and document artifacts of an object-oriented software development system. There are nine modeling diagrams that represent the architectural blueprints of the systems development environment.

- Use case diagrams
- Class diagrams
- Object diagrams
- Sequence diagrams
- Collaboration diagrams
- Statechart diagrams
- Activity diagrams
- Component diagrams
- Deployment diagrams

#### 15.1.1 Use Case diagrams

Use-case diagrams describe applications from the position of the external observer. It contains a stick figure for an actor, a message arrow to represent communication, and an oval to represent use-case.

Figure 0.1: Use Case

![](img/500fa2fbde6ba78103d41f877ba6eb8c_189_0.png)

You can have a single actor initiate multiple message requests to a single use case or several use case processes. The benefits of these types of diagrams are to demonstrate scenarios for application features.

#### 15.1.2 Class diagrams

The class diagram gives an overview of the systems relationship with another static class relationships. The class relationship consists of the following:

- association - a relationship between two or more classes designated by a line connecting the class diagrams.
- aggregation - an association represented by a diamond connecting to the end as part containing the whole
- generalization - is a link represented by a triangle designating a superclass.
- multiplicity - represented by (0..1) zero or 1 instance, (0..*) no limit, 1 exactly 1 instance, or (1..*) at least one instance.

Every diagram should have at least a class, association, and multiplicities.

Figure 0.2: Class Diagram

![](img/500fa2fbde6ba78103d41f877ba6eb8c_190_0.png)

#### 15.1.3 Object diagrams

Class diagrams can be exceptionally detailed and utilize a lot of space. From a visual perspective, they may seem to clutter up the screen though they can be very helpful. An object diagram is a condensed diagram listing only the classes and their dependencies.

Figure 0.3: Object Diagrams

![](img/500fa2fbde6ba78103d41f877ba6eb8c_191_0.png)

#### 15.1.4 Activity diagrams

Sequence diagrams, collaboration diagrams, and 'statechart' diagrams, are well beyond the scope of this chapter. Activity diagrams are similar to flowcharts that show how activities depend on one another. The activity chart uses the same symbols as the state chart with the exception of the state bubble. The state chart focuses on the one flow of the process transitions rather than the overall flow. The widgets of an activity include the following:

- Start and stop - designated as dark dot
- Activity - square with rounded edges. More rounded than state widget.
- Transition - line with arrows connecting activities and branches.
- Branch - represented by a diamond to indicate a decision.
- Fork/union - represented by short thick bold line.

Figure 0.4: Activity Diagram
