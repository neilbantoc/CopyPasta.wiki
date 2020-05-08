# Setup
## Required Software
1. VSCode (Or any editor)
2. Python
3. Django
```shell
pip install django
python -m django --version
```

## Create new project
```
django-admin startproject <project_name>
```

## Run server
```shell
python manage.py runserver
```

## Create new application
```shell
django-admin startapp <project_name>
```



***
# Views and Url mapping

## Create a "Home" page within a "Home" app

### "Home" App

In `home/view.py` (provided that django-admin startapp was ran)

```python
from django.shortcuts import render
from django.http import HttpResponse

def home(request):
  return HttpResponse('<h1>Home</h1>')
```

In `home/urls.py` (create if N/A)
```python
from django.urls import path
from . import views

urlpatterns = [
  path('', views.home, name='home')
]
```

### Root Project

In `<project>/urls.py`
```python
from django.contrib import admin
from django.urls import path, include


urlpatterns = [
  path('admin/', admin.site.urls)
  path('home/', include('blogs.urls'))
]
```


***
# Templates

## Create `<app>/templates/<app>/<template>.html` <- Important

```html
<!DOCTYPE html>
<html>
    <head>
        <title></title>
    </head>
    <body>
        <h1>Hello</h1>
    </body>
</html>
```

## Install app to main project

Copy class name from `<app>/apps.py`

```python
from django.apps import AppConfig

class <App>Config(AppConfig): // copy `<App>Config`
  name = 'home'
```

## Install app to project

In `<project>/settings.py`:

```python
...

INSTALLED_APPS = [
  '<app>.apps.<AppConfig>',
]

## Invoke Render

In `<app>/views.py`

def <page>(request):
  return render(request, '<app>/<template>.html') 
```

***

# Passing data to templates

## Pass data to template from views

In `<app>/views.py`

```python
def <page>(request)
  return render(request, '<app>/<template>.html')
```

## Add code blocks in html template

```
<head>
  {% if title %}
  <title> Home - {{ title }}</title>
  {% else %}
  <title> Home </title>
  {% endif %}
</head>
<body>
  {% for post in posts %}
    <h1>{{ post.title }}</h1>
  {% endfor %}
</body>
```

# Template Inheritance using blocks

In base template
```
<body>
  {% block content %}{% endblock %}
</body>
```

In child template
```
{% extends "<app>/<template.html>" %}
{% block content %}
  {% for post in posts %}
{% endblock content %}
...
```


***

# Static Content (CSS, Javascript, etc)

## Create static folder

In `<app>/` create new folder `static`
In `<app>/static/` create new folder `<app>`
In `<app>/static/<app>/` create static files

## Load Static folder and link static resource

In `<app>/templates/<app>/<template>.html`

```
{% load static %}
<!DOCTYPE html>
...
<head>
  <link rel="stylesheet" type="text/css" href="{% static '<app>/<style>.css'}"
</head>

```

# Adding Site-wide URL links to pages

Given `links.py`:

```python
urlpatterns = [
  path('', views.<page>, name='<page-name>')
]
```

In `<template>.html`
```
<a href="{% url '<page-name> %}"
```

# Models

## Create models.py in App

```python
from django.db import models

class Tweet(models.Model):
  content = models.TextField()
  image = models.FileField(upload_to=images/', blank=True, null=True)
```