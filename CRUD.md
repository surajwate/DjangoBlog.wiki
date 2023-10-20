# Create, Update, and Delete Posts


## Class Based View

### List View

We are going to finish this task by using a class-based view. For this we have to create a new class based view in `views.py` of blog app.

```python
from django.views.generic import ListView, DetailView
from .models import Post

class PostListView(ListView):
    model = Post
    template_name = 'blog/home.html' # <app>/<model>_<viewtype>.html
    context_object_name = 'posts' # default is object_list
    ordering = ['-date_posted'] # '-' means reverse order
```

Here we are assigning the Post model to a model variable and, the home page template to the `template_name` variable.
The third variable is context_object_name. This variable passes the context to the template. The default name of the context which it passes is object_list, but since we have already created a template to which we are passing the context named 'posts', we are renaming the context_object_name as 'posts.
The fourth variable is `ordering`, which is the order in which our list will be displayed.


Also add this new view to `urls.py`

```python
from django.urls import path
from .views import PostListView
from . import views

urlpatterns = [
    path('', PostListView.as_view(), name='blog-home'),
    path('about/', views.about, name='blog-about'),
]
```

### Detail View

We will create a new detail view in the `views.py` file to display individual posts.

```python
class PostDetailView(DetailView):
    model = Post
```

And to route this view, we will add this view to `urls.py`

```python
from django.urls import path
from .views import PostListView, PostDetailView
from . import views

urlpatterns = [
    path('', PostListView.as_view(), name='blog-home'),
    path('post/<int:pk>/', PostDetailView.as_view(), name='post-detail'),
    path('about/', views.about, name='blog-about'),
]
```
pk is primary key. It is the naming convention of the django. And we declared it int, so the route will accept only the integer value to this variable.

#### Template

For this view we will create a new template. The naming convention for the Django class-based view template is `<app>/<model>_<viewtype>.html`. So we have the app name blog, model name post and our view type is detail. So we will create a template `post_detail.html`.

```html
{% extends "blog/base.html" %}
{% block content %}

    <article class="media content-section">
        <img class="rounded-circle article-img" src="{{ object.author.profile.image.url }}">
        <div class="media-body">
            <div class="article-metadata">
                <a class="mr-2" href="#">{{ object.author }}</a>
                <small class="text-muted">{{ object.date_posted|date:"F d, Y" }}</small>
            </div>
        <h2 class="article-title">{{ object.title }}</h2>
        <p class="article-content">{{ object.content }}</p>
        </div>
    </article>

{% endblock content %}

```
We have used the context variable `object`, the standard Django convention. 



## Create

To create a new post, we will add `PostCreateView` in `views.py`.

```python
class PostCreateView(CreateView):
    model = Post
    fields = ['title', 'content']
```
This view will pass the context as a form since it will display the page to get the content from the user.