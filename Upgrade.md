Upgrade
=======

This page describes what to do when pulling a new revision. Before any operation, remember to activate the virtual environment first.

## Re-collect Static Files
```bash
$ python manage.py collectstatic
```

## Migrate Database
```bash
$ python manage.py migrate
```