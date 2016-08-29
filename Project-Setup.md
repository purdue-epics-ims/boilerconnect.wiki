## Setting up venv
    sudo apt-get virtualenv
    virtualenv venv
## Enter the virtual env
    source venv/bin/activate
## Install packages
    pip install -r requirement.txt
## Populate the database
    python populate.py
    > if above command fails with the following message
    > django.core.management.base.CommandError: App 'dbtest' does not have migrations.
    > then run
    > python manage.py makemigrations --empty dbtest
    > run python populate.py again
## Run the server
    python manage.py runserver