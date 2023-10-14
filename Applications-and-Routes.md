This section will add a blog app and route some URLs.

## Blog app

You can use the following command to add a blog app.

```cmd
python manage.py startapp blog
```

This will create a `blog` folder in django_project. You'll need to add the urls.py file to this folder to route the URLs. The folder structure will be

![image](https://github.com/surajwate/DjangoBlog/assets/414472/013ca5fd-d57d-48fa-881a-811866af32dc)

The `urls.py` file in the django_project is for the urls of your main project. This main project can have many apps. Just now, we have created a blog app. So, the urls.py file we have created in the blog folder is for urls of the blog app.

## Views 

Next, we will create views for the blog app. Views contain the functions that render the content on the website. For this, we have to edit the `blog/views.py` file.

```python
from django.shortcuts import render
from django.http import HttpResponse

def home(request):
    return HttpResponse('<h1>Blog Home</h1>')

def about(request):
    return HttpResponse('<h1>Blog About</h1>')
```
We are importing **HttpResponse** from `django.http` to render an HTML for the view function. There are other ways to render html, which we will implement later.


## URLs

The `urls.py` file from django_project contain the URL configuration for the django_project. From here we can direct the urls to other apps of the project. In the following code we are directing the urls to our blog. We are using `include` function from `django.urls` to reroute the `.../blog/` link to `blog.urls` file.

```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('blog/', include('blog.urls')),
]
```

The following is the code from `urls.py` of the blog app. It directs the urls to the view functions of the blog app.

```python
from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name='blog-home'),
    path('about/', views.about, name='blog-about'),
]
```

## Conclusion

So basically when you go to the website, the website looks all the registered urls on urls.py of the main project. If it doesn't get the matching url it shows an error, and if it gets the matching url it reroutes to that location. In our app, it reroute to '.../admin' or '.../blog'. 