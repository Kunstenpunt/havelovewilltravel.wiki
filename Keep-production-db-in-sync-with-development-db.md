Get data from heroko: 
heroku run python manage.py dumpdata --natural-foreign --exclude auth.permission --exclude contenttypes --indent 4 -a hlwtadmin > 20200616.json

Loaddata