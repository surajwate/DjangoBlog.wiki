## Users App

We are creating a new app called users to manage all the users of the blog app. The following command is used to create an app.

```cmd
python manage.py startapp users
```

## Validation

We do the validation in `users/view.py` file. We import `UserCreationForm` to utilize inbuilt function to create form. The create a function register to render the form. In this else condition will be executed and render `users/register.html` when the request method is not `POST`. Then when we fill the form and post the form, it will create a save the form with creation of new user and display the flash message.

```python
from django.shortcuts import render, redirect
from django.contrib.auth.forms import UserCreationForm
from django.contrib import messages

def register(request):
    if request.method == 'POST':
        form = UserCreationForm(request.POST)
        if form.is_valid():
            form.save()  # save the user
            username = form.cleaned_data.get('username')
            messages.success(request, f'Account created for {username}!')
            return redirect('blog-home')
    else:
        form = UserCreationForm()
    return render(request, 'users/register.html', {'form': form})
```

## Flash message

We will modify the base template to display the flash message.

```html
        <div class="col-md-8">
            {% if messages %}
                {% for message in messages %}
                    <div class="alert alert-{{ message.tags }}">
                        {{ message }}
                    </div>
                {% endfor %}
            {% endif %}
            
            {% block content %}{% endblock %}
        </div>
```

## Modifying form

The UserCreationForm have only username and password field. If we want additional field we will have to modify the form. For that we will create new file in users app, form.py

```python
from django import forms
from django.contrib.auth.models import User
from django.contrib.auth.forms import UserCreationForm


class UserRegisterForm(UserCreationForm):
    email = forms.EmailField()

    class Meta:  # gives us a nested namespace for configurations and keeps the configurations in one place
        model = User
        fields = ['username', 'email', 'password1', 'password2']
```

And now we will use this form in our views function.


## Styling form

We will use crispy form to style the form.

```cmd
pip install crispy-bootstrap5
```

Edit the project setting file

```python
INSTALLED_APPS = (
    ...
    "crispy_forms",
    "crispy_bootstrap5",
    ...
)

CRISPY_ALLOWED_TEMPLATE_PACKS = "bootstrap5"

CRISPY_TEMPLATE_PACK = "bootstrap5"
```

Then we can implement this crispy in register.html

```html
{% extends "blog/base.html" %}
{% load crispy_forms_tags %}

            <fieldset class="form-group">
                <legend class="border-bottom mb-4">Join Today</legend>
                {{ form|crispy }}
            </fieldset>

```