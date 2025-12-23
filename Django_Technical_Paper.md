# Django Technical Paper

## 1. Settings File in Django

The settings.py file is the main configuration file of a Django project.

**It controls:**

* Installed applications

* Middleware

* Database configuration

* Security settings

* Templates

* Static files

* Secret keys

In short, it defines how the Django project behaves.


### What is SECRET_KEY?

SECRET_KEY is a unique, random string used by Django for security purposes.

**Why it is important:**

* Used to encrypt sessions

* Used for password hashing

* Used to protect against CSRF attacks

* Used in cryptographic signing

**Important note:**

* It must be kept secret

* Should never be shared or uploaded to GitHub

* In production, it is usually stored in environment variables

### Default Django Apps (INSTALLED_APPS)

When a new Django project is created, these default apps are included:

1. **django.contrib.admin** – Admin interface

2. **django.contrib.auth** – Authentication system (users, passwords)

3. **django.contrib.contenttypes** – Handles different models

4. **django.contrib.sessions** – Session management

5. **django.contrib.messages** – Messaging framework

6. **django.contrib.staticfiles** – Static file handling (CSS, JS, images)

### What is Middleware?

**Middleware** is a layer between:

* **Request** (from browser)
and

* **Response**(from Django server)

It processes requests before they reach the view and responses before they are sent back to the user.

**Uses of middleware:**

* Security checks

* Authentication

* Preventing attacks

### Types of Middleware (with Security Focus)

**Common Django Middleware:**

**1. SecurityMiddleware**

* Protects against common security threats

* Adds security headers

**2. SessionMiddleware**

* Manages user sessions

**3. AuthenticationMiddleware**

* Adds user information to requests

**4. CSRFViewMiddleware**

* Protects against CSRF attacks

**5. Clickjacking Protection Middleware**

*Prevents UI redress attacks

### Django Security (Overview)

Django is designed to be secure by default.

**It provides built-in protection against:**

* CSRF
* XSS
* SQL Injection
* Clickjacking
* Password attacks

### CSRF (Cross-Site Request Forgery)

**What is CSRF?**

An attack where a malicious website tricks a logged-in user into submitting a request without their knowledge.

**Example:**

User is logged into a bank site → visits a malicious site → money transfer happens silently.

**Django Protection:**

* Uses CSRF tokens

* Every form has a unique token

* Django verifies the token before processing requests

### XSS (Cross-Site Scripting)

**What is XSS?**

An attack where malicious JavaScript code is injected into a website.

**Example:**

Attacker inserts a script that steals cookies or session data.

**Django Protection:**

* Automatically escapes HTML in templates

* Prevents execution of malicious scripts

* Safe template system

### Clickjacking

**What is Clickjacking?**

An attack where a user is tricked into clicking something different from what they see.

**Example:**

A fake button placed over a real button.

**Django Protection:**

* Uses X-Frame-Options header

* Prevents site from being loaded inside an iframe

### Other Important Middleware

* **CommonMiddleware** – URL rewriting and optimizations

* **MessageMiddleware** – Flash messages

* **LocaleMiddleware** – Language and localization

* **GZipMiddleware** – Compresses responses for speed

### What is WSGI (Web Server Gateway Interface)?

**WSGI** is a **standard interface** between:

* Web servers (like Apache, Nginx)

* Python web applications (like Django)

**Simple Explanation:**

WSGI allows Django to communicate with a web server.

**Why WSGI is needed:**

* Web servers understand HTTP

* Django is written in Python

* WSGI acts as a bridge between them

**Example:**

Browser → Web Server → WSGI → Django App → Response

## 2. Models file

### Models File in Django

The **models.py** file defines the **database structure** of a Django application.

* Each model represents a database table

* Each field represents a column

* Each object represents a row

* Django automatically converts models into SQL tables using migrations.

### What is on_delete=CASCADE?

**on_delete** tells Django **what should happen to related records** when the referenced object is deleted.

**CASCADE Meaning:**

If the **parent object is deleted**, all related **child objects are also deleted** automatically.

**Example:**
``` python
class Team(models.Model):
    name = models.CharField(max_length=100)

class Player(models.Model):
    team = models.ForeignKey(Team, on_delete=models.CASCADE)
```

**Explanation:**

* If a Team is deleted

* All Players belonging to that team are deleted

**Why it is used:**

* Maintains database integrity

* Prevents orphan records

### Django Model Fields (Broad Understanding)

Fields define what type of data is stored in the database.

**Common Field Types:**

**Text Fields**

* **CharField** – Short text (name, title)

* **TextField** – Long text (description, comments)

**Number Fields**

* **IntegerField** – Whole numbers

* **FloatField** – Decimal numbers

* **DecimalField** – Precise decimals (money)

**Date & Time Fields**

* **DateField** – Date only

* **TimeField**– Time only

* **DateTimeField** – Date and time

**Boolean Field**

* **BooleanField** – True / False

**Relationship Fields**

* **ForeignKey** – One-to-many relationship

* **OneToOneField** – One-to-one relationship

* **ManyToManyField**– Many-to-many relationship

**File Fields**

* **FileField**– Upload files

* **ImageField** – Upload images

### Validators in Django (Simple Explanation)

**Validators** are used to **check data before saving it to the database.**

They ensure that the data is correct and safe.

**Built-in Validators:**

* **MaxLengthValidator** – Limits text length

* **MinValueValidator** – Minimum numeric value

* **MaxValueValidator** – Maximum numeric value

* **EmailValidator** – Valid email format

* **RegexValidator** – Matches a pattern

### Difference Between Python Module and Python Class

| Feature | Python Module | Python Class |
|-------|---------------|--------------|
| **Definition** | A file containing Python code | A blueprint for creating objects |
| **Purpose** | Organize code | Create objects with data and behavior |
| **Example** | `math.py`, `models.py` | `User`, `Car`, `Student` |
| **Contains** | Functions, variables, and classes | Variables (attributes) and methods |
| **Reusability** | Reused by importing | Reused by creating objects |

## 3. Django ORM

### Django ORM

Django ORM (Object Relational Mapper) allows us to work with the database using Python code instead of writing SQL queries.

**Example:**
``` python
Student.objects.all()
```

This fetches all student records from the database.

### Using ORM Queries in Django Shell

Django Shell allows us to run ORM queries interactively to test and manage data.

**Example:**
``` bash
python manage.py shell
```
``` python
from app.models import Student
Student.objects.create(name="Rahul", age=20)
```

### Turning ORM to SQL in Django Shell

Django can show the actual SQL query generated from an ORM query.

**Example:**
``` python
print(Student.objects.all().query)
```

This displays the SQL command executed in the database.

### What are Aggregations?

Aggregations are used to calculate summary values from many records.

**Example:**
``` python
from django.db.models import Avg
Student.objects.aggregate(Avg("age"))
```
This calculates the average age of all students.

### What are Annotations?

Annotations add calculated values to each object in the query result.

**Example:**
``` python
from django.db.models import Count
Course.objects.annotate(total_students=Count("students"))
```
Each course will have a total_students value.

### What is a Migration File? Why is it needed?

A migration file is used to track changes in models and apply them to the database.

**Why needed:**

* Keeps database structure in sync with models

* Allows version control of database changes

**Example:**
``` bash
python manage.py makemigrations
python manage.py migrate
```

### What are SQL Transactions? (Non-ORM Concept)

SQL transactions group multiple database operations into one unit.

**Example:**

* Withdraw money

* Deposit money

Both must succeed, or both fail.

### What are Atomic Transactions?

Atomic transactions ensure that either all operations succeed or none are saved.

**Example (Django):**
``` python
from django.db import transaction

with transaction.atomic():
    order.save()
    payment.save()
```

If any error occurs, all changes are rolled back.