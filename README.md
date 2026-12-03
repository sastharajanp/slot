# Ex03 Time Table
## Date: 2 / 12 / 2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
### Views.py
```
from django.shortcuts import render

def home(request):
    return render(request, 'timetable.html')
```
### timetable/url.py
```
from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name='home'),
]
```

### Settings.py
```
from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name='home'),
]
```

### Timetable.html
```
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
```

## OUTPUT

<img width="1896" height="913" alt="image" src="https://github.com/user-attachments/assets/798d2487-df1c-42d2-a943-f53b1aa431e9" />

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
