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

## OUTPUT

<img width="1896" height="913" alt="image" src="https://github.com/user-attachments/assets/798d2487-df1c-42d2-a943-f53b1aa431e9" />

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
