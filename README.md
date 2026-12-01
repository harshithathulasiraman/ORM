# Ex02 Django ORM Web Application
## Date: 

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
from django.contrib import admin
from .models import swiggy, swiggyAdmin
admin.site.register(swiggy, swiggyAdmin)
from django.db import models
from django.contrib import admin
class swiggy(models.Model):
    swiggy_id=models.IntegerField()
    customer_name=models.CharField(max_length=100)
    food_name=models.CharField(max_length=100)
    price=models.IntegerField()
    rating=models.FloatField()

class swiggyAdmin(admin.ModelAdmin):
    list_display=('swiggy_id','customer_name','food_name','price','rating')


## OUTPUT
<img width="1907" height="587" alt="Screenshot 2026-12-01 143100" src="https://github.com/user-attachments/assets/0ad79274-e823-4823-b4ed-b6332011d20b" />

Include the screenshot of your admin page.


## RESULT
Thus the program for creating E-commerce website database using ORM hass been executed successfully
