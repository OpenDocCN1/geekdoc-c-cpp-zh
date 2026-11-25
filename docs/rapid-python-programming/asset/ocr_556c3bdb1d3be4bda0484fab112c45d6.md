goal a Web Framework is needed. Plenty of web frameworks exist for python. They are often referred to as Content Management Frameworks ( CMF), or interpreted as Content Management Systems ( CMS).

Django uses a Model-View-Controller ( MVC), which is a method for developing software by defining and accessing data via a model, but separate from request and routing logic. This model is also separate from the user interface or ( view).

MVC allows the components to be loosely coupled. A developer can change the URL for a given part of the application without effecting the underlying implementation. A designer can change a page's HTML without having to touch the Python code that renders it. And a database 'admin' can rename a database table and specify the change in a single place rather than having to run search and replace for dozens of files.

# 13.1.1 Setting up django

Using a Debian based flavor of Linux like Ubuntu, you can get the packages by using apt package manager. Type the following command: `apt-get install python-django`. If you are running a Mac OS type: `pip install Django` You will need to be root to run for the command above to work.

All site development should be done outside of Apache. Integration of Apache will come at the end of the tutorial.

# 13.1.2 start project

To create a directory name that will contain the project data, first type in the following command:

```
```
django-admin.py startproject fooblah
```
```

The directory fooblah will contain 4 files.

+   1. __init__.py: place holder for python modules
+   2. manage.py: to fire up services
+   3. settings.py: implied
+   4. urls.py: path, search using regular expressions

Then run the following in the “fooblah” directory:

```
```
python manage.py runserver
```
```

This will start Django framework on port 8000. By default you can visit: