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

    def form_valid(self, form):
        form.instance.author = self.request.user
        return super().form_valid(form)
```
We have added the form_valid function by overriding the parent form_valid class to add the author to the model.

Create view will pass the context as a form since it will display the page to get the content from the user. Therefore, according to the naming convention of Django, which is `<app>/<model>_<viewtype>.html`. We will name our template `post_form.html`.

```html
{% extends "blog/base.html" %}
{% load crispy_forms_tags %}

{% block content %}
    <div class="content-section">
        <form action="" method="post">
            {% csrf_token %}
            <fieldset class="form-group">
                <legend class="border-bottom mb-4">Blog Post</legend>
                {{ form|crispy }}
            </fieldset>
            <div class="form-group">
                <button class="btn btn-outline-info" type="submit">Post</button>
            </div>
        </form>
    </div>
{% endblock content %}

```

Till this point the post will be created by the form, but there will be a routing issue. To solve this we will have to add get_absolute_url to the model so that model can understand where to route the user after creating a new post. For that we will add function to the model.

```python
from django.db import models
from django.utils import timezone
from django.contrib.auth.models import User
from django.urls import reverse

class Post(models.Model):
    title = models.CharField(max_length=100)
    content = models.TextField()
    date_posted = models.DateTimeField(default=timezone.now)
    author = models.ForeignKey(User, on_delete=models.CASCADE)

    def __str__(self):
        return self.title
    
    # This method will return the url as a string
    def get_absolute_url(self):
        return reverse('post-detail', kwargs={'pk': self.pk})
```

To create a new post a user must login. In the function based view we can add decorator. But in class based view we use mixin instead. To apply this we will have to update the PostCreateView.

```python
from django.contrib.auth.mixins import LoginRequiredMixin

class PostCreateView(LoginRequiredMixin, CreateView):
    model = Post
    fields = ['title', 'content']

    def form_valid(self, form):
        form.instance.author = self.request.user
        return super().form_valid(form)
```

## Update

To update the post we will add new update view.

```python
class PostUpdateView(LoginRequiredMixin, UserPassesTestMixin, UpdateView):
    model = Post
    fields = ['title', 'content']

    # This method will ensure that only the author of a post can update it
    def form_valid(self, form):
        form.instance.author = self.request.user
        return super().form_valid(form)
    
    def test_func(self) -> bool | None:
        # return super().test_func() and self.request.user == self.get_object().author
        post = self.get_object()
        if self.request.user == post.author:
            return True
        return False
```