# Ex08 CAMU Schedule using Bootstrap


## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :

### schedule/templates/index.html

```html
<!DOCTYPE html>
<html lang="en" data-bs-theme="dark">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>CAMU Schedule</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="d-flex flex-column min-vh-100">

  <!-- Navigation bar -->
  <nav class="navbar navbar-expand-md bg-primary sticky-top">
    <div class="container">
      <a class="navbar-brand fw-bold" href="#">CAMU Schedule</a>
      <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#menu" aria-controls="menu" aria-expanded="false" aria-label="Toggle navigation">
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="menu">
        <ul class="navbar-nav ms-auto">
          <li class="nav-item"><a class="nav-link" href="#timetable">Timetable</a></li>
          <li class="nav-item"><a class="nav-link" href="#courses">Courses</a></li>
        </ul>
      </div>
    </div>
  </nav>

  <main class="container my-4 flex-grow-1">

    <!-- Heading -->
    <header class="text-center mb-4" id="timetable">
      <h1 class="display-6 fw-bold">Class Timetable</h1>
      <p class="text-body-secondary mb-0">Academic Year 2026–2027 (Odd Semester)</p>
    </header>

    <!-- Timetable -->
    <div class="card shadow mb-4">
      <div class="table-responsive">
        <table class="table table-bordered table-striped table-hover text-center align-middle text-nowrap mb-0">
          <thead class="table-primary">
            <tr>
              <th scope="col">Day / Time</th>
              <th scope="col">8 – 9</th>
              <th scope="col">9 – 10</th>
              <th scope="col">10 – 11</th>
              <th scope="col">11 – 12</th>
              <th scope="col">12 – 1</th>
              <th scope="col">1 – 2</th>
              <th scope="col">2 – 3</th>
              <th scope="col">3 – 4</th>
              <th scope="col">4 – 5</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <th scope="row">Monday</th>
              <td class="text-body-tertiary">–</td>
              <td class="text-body-tertiary">–</td>
              <td colspan="2"><div class="badge text-bg-primary text-wrap w-100 py-3">Web App Development<br><span class="fw-normal">19AI414</span></div></td>
              <td class="text-body-tertiary">–</td>
              <td colspan="2"><div class="badge text-bg-warning text-wrap w-100 py-3">Computer Networks<br><span class="fw-normal">19CS406</span></div></td>
              <td class="text-body-tertiary">–</td>
              <td class="text-body-tertiary">–</td>
            </tr>
            <tr>
              <th scope="row">Tuesday</th>
              <td class="text-body-tertiary">–</td>
              <td class="text-body-tertiary">–</td>
              <td colspan="2"><div class="badge text-bg-primary text-wrap w-100 py-3">Web App Development<br><span class="fw-normal">19AI414</span></div></td>
              <td class="text-body-tertiary">–</td>
              <td colspan="2"><div class="badge text-bg-primary text-wrap w-100 py-3">Web App Development<br><span class="fw-normal">19AI414</span></div></td>
              <td colspan="2"><div class="badge text-bg-success text-wrap w-100 py-3">Machine Learning<br><span class="fw-normal">19AI410</span></div></td>
            </tr>
            <tr>
              <th scope="row">Wednesday</th>
              <td class="text-body-tertiary">–</td>
              <td class="text-body-tertiary">–</td>
              <td colspan="2"><div class="badge text-bg-warning text-wrap w-100 py-3">Computer Networks<br><span class="fw-normal">19CS406</span></div></td>
              <td class="text-body-tertiary">–</td>
              <td class="text-body-tertiary">–</td>
              <td class="text-body-tertiary">–</td>
              <td colspan="2"><div class="badge text-bg-success text-wrap w-100 py-3">Machine Learning<br><span class="fw-normal">19AI410</span></div></td>
            </tr>
            <tr>
              <th scope="row">Thursday</th>
              <td class="text-body-tertiary">–</td>
              <td class="text-body-tertiary">–</td>
              <td class="text-body-tertiary">–</td>
              <td class="text-body-tertiary">–</td>
              <td class="text-body-tertiary">–</td>
              <td colspan="2"><div class="badge text-bg-success text-wrap w-100 py-3">Machine Learning<br><span class="fw-normal">19AI410</span></div></td>
              <td class="text-body-tertiary">–</td>
              <td class="text-body-tertiary">–</td>
            </tr>
            <tr>
              <th scope="row">Friday</th>
              <td class="text-body-tertiary">–</td>
              <td class="text-body-tertiary">–</td>
              <td colspan="2"><div class="badge text-bg-warning text-wrap w-100 py-3">Computer Networks<br><span class="fw-normal">19CS406</span></div></td>
              <td class="text-body-tertiary">–</td>
              <td class="text-body-tertiary">–</td>
              <td class="text-body-tertiary">–</td>
              <td colspan="2"><div class="badge text-bg-success text-wrap w-100 py-3">Machine Learning<br><span class="fw-normal">19AI410</span></div></td>
            </tr>
            <tr>
              <th scope="row">Saturday</th>
              <td colspan="2"><div class="badge text-bg-primary text-wrap w-100 py-3">Web App Development<br><span class="fw-normal">19AI414</span></div></td>
              <td colspan="2"><div class="badge text-bg-warning text-wrap w-100 py-3">Computer Networks<br><span class="fw-normal">19CS406</span></div></td>
              <td class="text-body-tertiary">–</td>
              <td class="text-body-tertiary">–</td>
              <td class="text-body-tertiary">–</td>
              <td class="text-body-tertiary">–</td>
              <td class="text-body-tertiary">–</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
    <p class="d-md-none text-center small text-body-secondary">Swipe the table sideways to see all hours.</p>

    <!-- Course details -->
    <section id="courses">
      <div class="row g-3">
        <div class="col-12 col-md-4">
          <div class="card h-100 border-0 border-top border-5 border-primary shadow-sm">
            <div class="card-body">
              <span class="badge text-bg-primary mb-2">19AI414</span>
              <h2 class="h6 card-title">Fundamentals of Web Application Development</h2>
              <p class="card-text text-body-secondary small mb-0">8 hours per week</p>
            </div>
          </div>
        </div>
        <div class="col-12 col-md-4">
          <div class="card h-100 border-0 border-top border-5 border-success shadow-sm">
            <div class="card-body">
              <span class="badge text-bg-success mb-2">19AI410</span>
              <h2 class="h6 card-title">Introduction to Machine Learning</h2>
              <p class="card-text text-body-secondary small mb-0">8 hours per week</p>
            </div>
          </div>
        </div>
        <div class="col-12 col-md-4">
          <div class="card h-100 border-0 border-top border-5 border-warning shadow-sm">
            <div class="card-body">
              <span class="badge text-bg-warning mb-2">19CS406</span>
              <h2 class="h6 card-title">Computer Networks</h2>
              <p class="card-text text-body-secondary small mb-0">8 hours per week</p>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- Footer -->
  <footer class="bg-body-tertiary border-top text-center py-3">
    <p class="mb-0">&copy; 2026 <strong>TINKU S</strong>. All rights reserved.</p>
  </footer>

  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

### schedule/views.py

```python
from django.shortcuts import render


def index(request):
    return render(request, "index.html")
```

### schedule/urls.py

```python
from django.urls import path
from . import views

urlpatterns = [
    path("", views.index, name="index"),
]
```

### camuproject/urls.py

```python
from django.urls import include, path

urlpatterns = [
    path("", include("schedule.urls")),
]
```

### camuproject/settings.py

```python
from pathlib import Path

BASE_DIR = Path(__file__).resolve().parent.parent

SECRET_KEY = "django-insecure-local-lab-key"
DEBUG = True
ALLOWED_HOSTS = ["localhost", "127.0.0.1"]

INSTALLED_APPS = [
    "django.contrib.staticfiles",
    "schedule",
]

MIDDLEWARE = ["django.middleware.common.CommonMiddleware"]

ROOT_URLCONF = "camuproject.urls"

TEMPLATES = [
    {
        "BACKEND": "django.template.backends.django.DjangoTemplates",
        "DIRS": [],
        "APP_DIRS": True,
        "OPTIONS": {},
    },
]

WSGI_APPLICATION = "camuproject.wsgi.application"
STATIC_URL = "static/"
```

## OUTPUT:

![alt text](<Screenshot 2026-12-08 120958.png>)




## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
