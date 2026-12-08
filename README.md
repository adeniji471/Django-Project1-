# Django Blog Project

A clean, modern blog built with Django — create, edit, and manage blog posts from the Django Admin panel.

## Features
- Blog Posts - Create, edit, delete posts
- Django Admin - Manage posts easily
- Clean URLs - Simple and SEO-friendly
- SQLite Database - Lightweight for development

## Tech Stack
- Backend: Python 3.12, Django 5.x
- Database: SQLite
- Frontend: Django Templates, HTML, CSS

## Quick Start
```bash
git clone https://github.com/adeniji471/Django-Project1-.git
cd Django-Project1-
python3 -m venv myvenv
source myvenv/bin/activate
pip install django
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
