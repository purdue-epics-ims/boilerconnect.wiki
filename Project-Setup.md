## Setting up venv
    pip install virtualenv
    virtualenv venv
## Enter the virtual env
    source venv/bin/activate
## Install packages
    pip install django==1.8.4 easy-thumbnails django-guardian django-notifications-hq pillow django-crispy-forms
## Populate the database
    python populate.py
## Run the server
    python manage.py runserver