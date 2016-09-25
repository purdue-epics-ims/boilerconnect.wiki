# Before pushing anything to the develop or master branch, make sure all test cases in tests.py pass.
### Make sure you cd into the directory contain manage.py
## Unit test command
    python manage.py test

## Coverage test
    coverage run --source='.' manage.py test dbtest

## To view the coverage test report
    coverage report