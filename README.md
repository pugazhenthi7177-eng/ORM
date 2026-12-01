# Ex02 Django ORM Web Application
## Date: 2/11/2026

## AIM
To develop a Django Application to store and retrieve data from a E-Commerce Website Database for Amazon or Flipkart using Object Relational Mapping(ORM).


## ENTITY RELATIONSHIP DIAGRAM



## DESIGN STEPS

### STEP 1:
Clone the problem from GitHub

### STEP 2:
Create a new app in Django project

### STEP 3:
Enter the code for admin.py and models.py

### STEP 4:
Execute Django admin and create details for 10 books

## PROGRAM
~~~

models.py

from django.db import models
from django.contrib import admin
# Create your models here.
class  Car(models.Model):
    name = models.CharField(max_length=100)
    model = models.CharField(max_length=100)
    year = models.IntegerField()
    price = models.DecimalField(max_digits=10, decimal_places=2)
class CarAdmin(admin.ModelAdmin):
    list_display = ('name', 'model', 'year', 'price')

admin.py

from django.contrib import admin
from .models import Car,CarAdmin

admin.site.register(Car, CarAdmin)
~~~


## OUTPUT

Include the screenshot of your admin page.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d78e1e16-23b1-4f25-a77d-6793bb35c56f" />



## RESULT
Thus the program for creating E-commerce website database using ORM hass been executed successfully
