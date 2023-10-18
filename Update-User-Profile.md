In this section we are going make changes in `forms.py` in user app to update the user data.

```python
from django import forms
from django.contrib.auth.models import User
from django.contrib.auth.forms import UserCreationForm
from .models import Profile


class UserRegisterForm(UserCreationForm):
    email = forms.EmailField()

    class Meta:  # gives us a nested namespace for configurations and keeps the configurations in one place
        model = User
        fields = ['username', 'email', 'password1', 'password2']


class UserUpdateForm(forms.ModelForm):  # allows us to update our username and email
    email = forms.EmailField()

    class Meta:
        model = User
        fields = ['username', 'email']


class ProfileUpdateForm(forms.ModelForm):  # allows us to update our profile image
    class Meta:
        model = Profile
        fields = ['image']
```

We have created two classes. `UserUpdateForm` to update the username and email. `ProfileUpdataForm` to update the profile picture.

Now, add the form in the `views.py` to update the view. In this code, we have updated the profile view function to pass the content from the form. 

```python
from django.shortcuts import render, redirect
from django.contrib import messages
from django.contrib.auth.decorators import login_required
from .forms import UserRegisterForm, UserUpdateForm, ProfileUpdateForm

def register(request):
    if request.method == 'POST':
        form = UserRegisterForm(request.POST)
        if form.is_valid():
            form.save()  # save the user
            username = form.cleaned_data.get('username')
            messages.success(request, f'Your account has been created! You are now able to log in')
            return redirect('login')
    else:
        form = UserRegisterForm()
    return render(request, 'users/register.html', {'form': form})

@login_required
def profile(request):
    u_form = UserUpdateForm()  # instance=request.user is to populate the form with the current user info
    p_form = ProfileUpdateForm()  # instance=request.user.profile is to populate the form with the current user info

    context = {
        'u_form': u_form,
        'p_form': p_form
    }
    return render(request, 'users/profile.html', context)
```

Now, we have to update the templates to incorporate those changes and load both forms. Also, in form, you have put the attribute enctype to handle the images.

```html
{% extends "blog/base.html" %}
{% load crispy_forms_tags %}

{% block content %}
    <div class="content-section">
        <div class="media">
        <img class="rounded-circle account-img" src="{{ user.profile.image.url }}">
        <div class="media-body">
            <h2 class="account-heading">{{ user.username }}</h2>
            <p class="text-secondary">{{ user.email }}</p>
        </div>
        </div>

        <form action="" method="post" enctype="multipart/form-data">
            {% csrf_token %}
            <fieldset class="form-group">
                <legend class="border-bottom mb-4">Profile Info</legend>
                {{ u_form|crispy }}
                {{ p_form|crispy }}
            </fieldset>
            <div class="form-group">
                <button class="btn btn-outline-info" type="submit">Update</button>
            </div>
        </form>
    </div>
{% endblock content %}

```

## Prepopulate the fields with existing values

We have made some changes in the profile function of the `views.py` file. 

```python
@login_required
def profile(request):
    if request.method == 'POST':  # if the form is submitted
        u_form = UserUpdateForm(request.POST, instance=request.user) 
        p_form = ProfileUpdateForm(request.POST, request.FILES, instance=request.user.profile)

        if u_form.is_valid() and p_form.is_valid():
            u_form.save()
            p_form.save()

            messages.success(request, f'Your account has been updates')
            return redirect('profile')

    else:
        u_form = UserUpdateForm(instance=request.user)
        p_form = ProfileUpdateForm(instance=request.user.profile)
    

    context = {
        'u_form': u_form,
        'p_form': p_form
    }
    return render(request, 'users/profile.html', context)
```

Now if profile function is passed POST request, the instances will be updated.


## Resizing Image

To resize the image of profile pic we have to override the save function of parent class in `models.py` file. We have updated a save function in the file. We have used pillow package to manipulate the image. There are other efficient ways to work with photos if application is very large.

```python
from django.db import models
from django.contrib.auth.models import User
from PIL import Image

class Profile(models.Model):
    user = models.OneToOneField(User, on_delete=models.CASCADE)
    image = models.ImageField(default='default.jpg', upload_to='profile_pics')

    def __str__(self):
        return f'{self.user.username} Profile'
    
    def save(self):  # overriding the save method of the parent class
        super().save()

        img = Image.open(self.image.path)  # opens the image of the current instance

        if img.height > 300 or img.width > 300:  # if the image is larger than 300x300
            output_size = (300, 300)
            img.thumbnail(output_size)  # resize the image
            img.save(self.image.path)
```



