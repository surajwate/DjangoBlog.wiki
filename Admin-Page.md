First, we have to migrate to create a database which will have the admin information. To migrate, use the following command.

```cmd
python manage.py makemigrations
python manage.py migrate
```

To create a admin user use the following command.

```cmd
python manage.py createsuperuser
```