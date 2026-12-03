Ex03 – Time Table

Date: 02/12/2026

AIM

To write an HTML webpage to display your slot timetable using Django.

ALGORITHM

STEP 1

Create a Django project using the "django-admin" command.

STEP 2

Create a Django app and configure it in "settings.py".

STEP 3

Create a static folder and insert the HTML and CSS code.

STEP 4

Create a simple timetable using the "<table>" tag in HTML.

STEP 5

Add the header row using the "<th>" tag and timetable details using the "<td>" tag.

STEP 6

Configure the URL and view to display the timetable webpage.

STEP 7

Execute the program using the "python manage.py runserver" command.

PROGRAM

Create the following project structure:

timetable_project/
│
├── manage.py
├── timetable_project/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
└── timetable/
    ├── __init__.py
    ├── views.py
    ├── urls.py
    └── templates/
        └── timetable.html

1. views.py

from django.shortcuts import render

def home(request):
    return render(request, 'timetable.html')

2. timetable/urls.py

from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name='home'),
]

3. timetable_project/urls.py

from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('timetable.urls')),
]

4. settings.py

Add "'timetable'" inside "INSTALLED_APPS".

INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'timetable',
]

5. timetable/templates/timetable.html

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Timetable - Sastharajan P</title>

<style>
body {
    font-family: Arial, sans-serif;
    margin: 20px;
    background: #f5f7fa;
    color: #222;
}

h1 {
    text-align: center;
    margin-bottom: 4px;
}

h2 {
    text-align: center;
    font-weight: normal;
    color: #555;
    margin-top: 0;
    font-size: 16px;
}

table {
    border-collapse: collapse;
    width: 100%;
    background: #fff;
    margin-top: 16px;
    font-size: 13px;
}

th, td {
    border: 1px solid #ccc;
    padding: 8px;
    text-align: center;
    vertical-align: middle;
}

th {
    background: #2c3e50;
    color: #fff;
}

td.time {
    background: #ecf0f1;
    font-weight: bold;
    white-space: nowrap;
}

.class {
    background: #d6eaf8;
}

.lunch {
    background: #fdebd0;
    font-weight: bold;
}

.free {
    color: #999;
}

.small {
    font-size: 11px;
    color: #555;
}
</style>
</head>

<body>

<h1>Sastharajan P</h1>

<h2>B.Tech Artificial Intelligence | Weekly Timetable | 02-09-2026 to 12-12-2026</h2>

<table>
<tr>
    <th>Time</th>
    <th>Monday</th>
    <th>Tuesday</th>
    <th>Wednesday</th>
    <th>Thursday</th>
    <th>Friday</th>
    <th>Saturday</th>
</tr>

<tr>
    <td class="time">08:00 AM – 10:00 AM</td>
    <td class="free">—</td>
    <td class="class">Mathematics for AI<br><span class="small">Prof. Bhuvaneswari G<br>UG-25, 3N1-3, AI</span></td>
    <td class="class">Mathematics for AI<br><span class="small">Prof. Bhuvaneswari G<br>UG-25, 3N1-3, AI</span></td>
    <td class="class">Career Development Skills<br><span class="small">Prof. Sanaa Parween<br>UG-25, 4U4-2, TRAINING</span></td>
    <td class="class">Mathematics for AI<br><span class="small">Prof. Bhuvaneswari G<br>UG-25, 3N1-3, AI</span></td>
    <td class="class">Public Speaking<br><span class="small">Prof. Sridevi B<br>UG-25, 4W2-1, ENGLISH</span></td>
</tr>

<tr>
    <td class="time">10:00 AM – 12:00 PM</td>
    <td class="class">Fundamentals of Web App Dev<br><span class="small">Prof. G Pandiyan<br>UG-04, 3O1-1, AI</span></td>
    <td class="class">Python Programming<br><span class="small">Prof. Harini Shamlin A<br>UG-04, 3Q1-1, AI</span></td>
    <td class="free">—</td>
    <td class="class">Python Programming<br><span class="small">Prof. Harini Shamlin A<br>UG-04, 3Q1-1, AI</span></td>
    <td class="free">—</td>
    <td class="class">Python Programming<br><span class="small">Prof. Harini Shamlin A<br>UG-04, 3Q1-1, AI</span></td>
</tr>

<tr>
    <td class="time">12:00 PM – 01:00 PM</td>
    <td class="lunch" colspan="6">LUNCH BREAK</td>
</tr>

<tr>
    <td class="time">01:00 PM – 03:00 PM</td>
    <td class="free">—</td>
    <td class="class">Basic Electrical &amp; Electronics Engg.<br><span class="small">Prof. Hari U<br>UG-05, 4X2-13, EEE</span></td>
    <td class="free">—</td>
    <td class="class">Public Speaking<br><span class="small">Prof. Sridevi B<br>UG-25, 4W2-1, ENGLISH</span></td>
    <td class="free">—</td>
    <td class="free">—</td>
</tr>

<tr>
    <td class="time">03:00 PM – 05:00 PM</td>
    <td class="class">Engineering Design &amp; Modelling<br><span class="small">Prof. Madhankumar A<br>UG-04, 4F3-1, AI (TSME210)</span></td>
    <td class="class">Engineering Design &amp; Modelling<br><span class="small">Prof. Madhankumar A<br>UG-04, 4F3-1, AI (TSME210)</span></td>
    <td class="free">—</td>
    <td class="class">Fundamentals of Web App Dev<br><span class="small">Prof. G Pandiyan<br>UG-04, 3O1-1, AI</span></td>
    <td class="free">—</td>
    <td class="class">Fundamentals of Web App Dev<br><span class="small">Prof. G Pandiyan<br>UG-04, 3O1-1, AI</span></td>
</tr>
</table>

</body>
</html>

EXECUTION

Run the following commands in the VS Code terminal:

pip install django
python manage.py migrate
python manage.py runserver

Open the browser and visit:

http://127.0.0.1:8000/

OUTPUT

The webpage displays the weekly slot timetable of Sastharajan P with subjects, faculty names, classroom details, timings and lunch break.

RESULT

Thus, the Django-based HTML webpage for displaying the weekly slot timetable was created and executed successfully using the Django development server.
