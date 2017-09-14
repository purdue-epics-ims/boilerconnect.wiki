This project is written using Python 2. Use the Python 2 versions of these commands, if applicable.

## Setting up venv
    sudo apt-get virtualenv
    virtualenv venv
## Enter the virtual env
    source venv/bin/activate
## Install packages
    pip install -r requirements.txt
## Populate the database
    python populate.py
if above command fails with the following message

    django.core.management.base.CommandError: App 'dbtest' does not have migrations.
then run

    python manage.py makemigrations --empty dbtest
    python populate.py
## Set up secret settings
In `johnslist/`, copy `secret_settings.py.template` to `secret_settings.py` and set the variables inside.
## Run the server
    python manage.py runserver