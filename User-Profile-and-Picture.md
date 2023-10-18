We will build a new profile model in users app and link it one-to-one with the `User` model. `CASCADE` means if a user is deleted a profile will also be deleted. But if a profile is deleted user won't get deleted.

```python
from django.db import models
from django.contrib.auth.models import User

class Profile(models.Model):
    user = models.OneToOneField(User, on_delete=models.CASCADE)
    image = models.ImageField(default='default.jpg', upload_to='profile_pics')

    def __str__(self):
        return f'{self.user.username} Profile'
```

To use the images, we will have to install the `Pillow` package. To make the changes to the model in the database, we will have to run the migration and migrate the changes.

```cmd
pip install Pillow
python manage.py makemigrations
python manage.py migrate
```

After creating a model, we have to register the model in `admin.py`.

```python 
from django.contrib import admin
from .models import Profile

admin.site.register(Profile)
```

Add the following code to the `settings.py` file.

```python
MEDIA_ROOT = os.path.join(BASE_DIR, 'media')
MEDIA_URL = '/media/'
```

Check the link to understand how to handle static files when in development. While deploying we have to make some changes.
https://docs.djangoproject.com/en/4.2/howto/static-files/#serving-files-uploaded-by-a-user-during-development

While in documentation the code to edit `urls.py` is as follows:

```python
from django.conf import settings
from django.conf.urls.static import static

urlpatterns = [
    # ... the rest of your URLconf goes here ...
] + static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

We have made some changes to take extra precaution and added setting to list only when we are in debug mode. So following is the updates code.

```python
from django.conf import settings
# ... rest of the imports

urlpatterns = [
    # ... the rest of your URLconf goes here ...
]


if settings.DEBUG:
    urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

## Create a profile for each user - Django Signals

To make a profile whenever a new user is created we will use django signals. Create a `signals.py` file in user app with following code.

```python
from django.db.models.signals import post_save
from django.contrib.auth.models import User
from django.dispatch import receiver
from .models import Profile


@receiver(post_save, sender=User)
def create_profile(sender, instance, created, **kwargs):
    if created:
        Profile.objects.create(user=instance)

@receiver(post_save, sender=User)
def save_profile(sender, instance, **kwargs):
    instance.profile.save()
```

We also have to import the signals. So create a ready function in `apps.py` file of user app.

```python
from django.apps import AppConfig


class UsersConfig(AppConfig):
    default_auto_field = 'django.db.models.BigAutoField'
    name = 'users'

    def ready(self):
    	import users.signals
```