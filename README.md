# Course — Django Learning Project

A Django course/learning project — project `gotolearing` (as named in settings) with a `courses` app and uploaded `files/`.

## Tech

Python · Django (via Pipenv) · SQLite · HTML templates + static files

## Run locally

```bash
pipenv install
pipenv shell

python manage.py migrate
python manage.py runserver      # http://127.0.0.1:8000/
```

Optional: `python manage.py createsuperuser` for `/admin/`, and `python manage.py collectstatic` before deploying static files.

## Project structure

```
gotolearing/   Project settings and root URLs
courses/       Courses app
files/         Uploaded/media files
db.sqlite3     Local SQLite database
manage.py      Django CLI entrypoint
```

## License

Personal project — all rights reserved.
