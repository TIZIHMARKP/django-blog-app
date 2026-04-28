# Django Blog Application

A minimalist blog application built with Django that allows admin users to perform CRUD operations. Blog posts display on a clean black-and-white static HTML page with newest posts appearing first.

![Django Version](https://www.djangoproject.com/m/img/logos/django-logo-positive.png)
![Python Version](https://www.python.org/static/img/python-logo.png)
![SQLite](https://img.shields.io/badge/sqlite-3-blue)
![Status](https://img.shields.io/badge/status-completed-brightgreen)

##  Screenshots

| Blog Homepage | Initial Setup |
|---------------|-------------|
| ![Homepage](./screenshots/homepage.png) | ![Admin](./screenshots/initsetup.png) |

| Create Post | Initial Html Page View |
|-------------|----------------|
| ![Create](./screenshots/postpageSetup.png) | ![List](./screenshots/template.png) |

*To see other screenshots, visite the `/screenshots` folder*

## Project Overview

This is my first Django project after completing an 8-hour Django course. The focus was on understanding core Django concepts without overcomplicating the frontend.

**Database:** SQLite (lightweight, no additional setup)

##  Features

### Administrator Capabilities (CRUD)
-  **Create** - Write new blog posts with title, date, and content
-  **Read** - View all posts on the homepage
-  **Update** - Edit existing blog posts
-  **Delete** - Remove unwanted posts

### Blog Post Structure
-  Title heading 📝
-  Date of creation/post
-  Text/content of the post

### Frontend Design
-  Minimal black-and-white static HTML/CSS
-  Responsive layout
-  Newest posts appear at the top 🔼
-  No JavaScript - pure Django templates

##  Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | Django 6.0.3 |
| Database | SQLite3 |
| Frontend | HTML5, CSS3 |
| Templating | Django Template Language (DTL) |

##  Project Structure

Blog-app/
├── screenshots/ # Project screenshots
├── blog/ # Project settings
│ ├── settings.py
│ └── urls.py
├── posts/ # Main blog application
│ ├── models.py # BlogPost model
│ ├── views.py # CRUD view logic
│ ├── admin.py # Admin interface
│ ├── urls.py # App URL routes
│__ templates/ # HTML templates

├── db.sqlite3 # SQLite database
├── manage.py
└── requirements.txt

##  Installation & Setup

### Prerequisites
- Python 3.13+ installed

### Step 1: Clone the Repository
```bash
git clone https://github.com/TIZIHMARKP/django-blog-app.git
cd django-blog-app
```
### Step 2: Create Virtual Environment

# Windows
python -m venv venv
venv\Scripts\activate

# Mac/Linux
python3 -m venv venv
source venv/bin/activate

## How It Works
### Creating a Blog Post

- Log in to admin panel /admin

- Click "Add" next to Blog posts

- Enter title, date, and content

- Click "Save"

- Visite the template landing page on loval host and see the output

## Future Improvements

- Add search functionality

- Add categories/tags for posts

- Implement pagination for many posts

- Add markdown support for blog content

- Deploy to PythonAnywhere or Render

##  License

This project is open source for educational purposes.

<div align="center"> <strong>⭐ Built after finishing my Django course ⭐</strong> <br/> <sub>Simple, functional, and database-driven</sub> <br/> <sub> Questions? Open an issue on GitHub</sub> <br /> April 2026 </div> 





