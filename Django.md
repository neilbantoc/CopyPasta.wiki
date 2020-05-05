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

## Create a "Home" page

In `view.py`

```python
from django.shortcuts import render
from django.http import HttpResponse

def home(request):
  return HttpResponse('<h1>Home</h1>')
```

In `urls.py` (create if N/A)
```python
from django.urls import path
from . import views

urlpatterns = [
  path('home/', views.home, name='home')
]
```