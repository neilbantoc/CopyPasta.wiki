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

# Views and Url mapping

## Create a "Home" page within a "Home" app

### "Home" App

In `home/view.py`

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