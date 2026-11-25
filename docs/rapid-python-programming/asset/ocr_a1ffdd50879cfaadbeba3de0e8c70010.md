```
os.path.join(BASE_DIR,'static'),
)
```

# 13.1.9 Basic Blog

Below is the scaffolding of a basic Blog.

```
python manage.py startapp blog
#urls.py
from blog.views import blog
url("^blog/', blog,"
#blog/models.py
class Post(models.Model):
    title=models.CharField(max_length=60)
    body=models.TextField()
    created = models.DateTimeField(auto_now_add=True)
    def __unicode__(self):
        return self.title
```

Also run the following: python manage.py makemigrations python manage.py migrate #settings.py add blog to INSTALLED_APPS

Now that you have created the model or 'DB' for a blog you can activate the database model by running the following: python manage.py makemigrations python manage.py migrate

A copy of the SQL query can be found in the app directory blog/migrations for historical purposes. Within the blog directory, find the admin.py file. If you do not see one, then create a new file and call it admin.py. The admin screen allows you to populate the new blog model you've created.

```
#blog/admin.py
from django.contrib import admin
from blog.models import Post
class PostAdmin(admin.ModelAdmin):
    search_fields=["title"]
admin.site.register(Post,PostAdmin)
```

Now that you have added an 'admin' tag. Visit the website http://localhost:8080/admin. Go to the blog and add a new post! It's just that easy! For the next part, create a couple of dummy posts. This will help us