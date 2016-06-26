## Setting up venv
    sudo apt-get virtualenv
    virtualenv venv
## Enter the virtual env
    source venv/bin/activate
## Install packages
    pip install -r requirement.txt
## Populate the database
    python populate.py
## Run the server
    python manage.py runserver