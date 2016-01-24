## Setting up venv
    pip install virtualenv
    virtualenv venv
## Enter the virtual env
    source venv/bin/activate
## Install packages
    pip install django==1.9.1 easy-thumbnails django-guardian django-notifications-hq==0.7.0 django-model-utils==2.3.1 pillow
## Populate the database
    python populate.py
## Run the server
    python manage.py runserver