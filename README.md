# Personal Site

The Django backend of my personal portfolio site (formerly hosted as `DimitriSamaha.github.io`): a landing page app on top of MySQL.

## Apps
- **`main`**: a single landing page app (`main/templates/main/index.html`).

## Tech stack
Python, Django, and MySQL.

## Requirements
```
pip install django mysqlclient
```
`django_website02/settings.py` is configured to use MySQL directly (engine `django.db.backends.mysql`, database `django_website02`, host `127.0.0.1:3306`, user `root`, password `root`). A local MySQL server with those credentials and a `django_website02` database is required before `migrate` will succeed.

## Running it
```
mysql -u root -p -e "CREATE DATABASE django_website02"
python manage.py migrate
python manage.py runserver
```
Then open http://127.0.0.1:8000/.
