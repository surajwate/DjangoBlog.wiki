## Update urls

We first have to update the project URLs to route your login/logout pages. The changes will be made in the project file `urls.py`. We are using templates from users app, you can use template from different location. We have also imported views from `django.contrib.auth`. 

```python
from django.contrib import admin
from django.contrib.auth import views as auth_views
from django.urls import path, include
from users import views as user_views  # new

urlpatterns = [
    path('admin/', admin.site.urls),
    path('register/', user_views.register, name='register'),
    path('login/', auth_views.LoginView.as_view(template_name='users/login.html'), name='login'),
    path('logout/', auth_views.LogoutView.as_view(template_name='users/logout.html'), name='logout'),
    path('blog/', include('blog.urls')),
]

```

## Templates

### Login

We will create a 'login.html' in users app

```html
{% extends "blog/base.html" %}
{% load crispy_forms_tags %}

{% block content %}
    <div class="content-section">
        <form action="" method="post">
            {% csrf_token %}
            <fieldset class="form-group">
                <legend class="border-bottom mb-4">Log In</legend>
                {{ form|crispy }}
            </fieldset>
            <div class="form-group">
                <button class="btn btn-outline-info" type="submit">Login</button>
            </div>
        </form>
        <div class="border-top pt-3">
            <small class="text-muted">
                Need An Account? <a class="ml-2" href="{% url 'register' %}">Sign Up Now</a>
            </small>
        </div>
    </div>
{% endblock content %}

```

Now when you login it will reroute to `http://localhost:8000/accounts/profile/`. But we don't want that, so we will make some changes in `settings.py`

```python
LOGIN_REDIRECT_URL = 'blog-home'
```

### Log Out

Create a logout template and route it to login if someone logout.

```html
{% extends "blog/base.html" %}

{% block content %}
    <h2>You have been logged out!</h2>
    <div class="border-top pt-3">
        <small class="text-muted">
            <a href="{% url 'login' %}">Log In Again</a>
        </small>
    </div>
{% endblock content %}

```

### Profile

Create a view in user app, create a template `profile.html`, register view in project urls and make a change in navigation bar of base template.

```python
def profile(request):
    return render(request, 'users/profile.html')
```

```html
{% extends "blog/base.html" %}
{% load crispy_forms_tags %}

{% block content %}
    <h1>{{ user.username }}</h1>
{% endblock content %}
```

```python
urlpatterns = [
    path('profile/', user_views.profile, name='profile'),
]

```

```html
        <div class="navbar-nav">
            {% if user.is_authenticated %}
                <a class="nav-item nav-link" href="{% url 'profile' %}">Profile</a>
                <a class="nav-item nav-link" href="{% url 'logout' %}">Logout</a>
            {% else %}
                <a class="nav-item nav-link" href="{% url 'login' %}">Login</a>
                <a class="nav-item nav-link" href="{% url 'register' %}">Register</a>
            {% endif %}
        </div>
```

### Condition to view profile

Display profile page only if user is login. To do this we have to use decorator which will use builtin function.

```python
from django.contrib.auth.decorators import login_required

@login_required
def profile(request):
    return render(request, 'users/profile.html')
```