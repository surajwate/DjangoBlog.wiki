# Create, Update, and Delete Posts


## Class Based View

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


