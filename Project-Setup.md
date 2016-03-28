## Setting up venv
    sudo apt-get virtualenv
    virtualenv venv
## Enter the virtual env
    source venv/bin/activate
## Install packages
    pip install django easy-thumbnails django-guardian django-notifications-hq django-model-utils pillow django-widget-tweaks django-sniplates
## Populate the database
    python populate.py
## Run the server
    python manage.py runserver