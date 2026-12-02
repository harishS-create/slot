# Ex02 Time Table
## Date:02 DECEMBER 2026

## AIM
To develop a website using Django to display the semester timetable.

## Tech Stack
- Python 3
- Django
- HTML / CSS

## Procedure

### Step 1: Fork and clone the repository
```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
```

### Step 2: Create a virtual environment and install Django
```bash
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install django
```

### Step 3: Create the Django project and application
```bash
django-admin startproject timetable_project .
python manage.py startapp timetable
```

### Step 4: Register the app
Add `'timetable'` to `INSTALLED_APPS` in `timetable_project/settings.py`.

### Step 5: Create the view
In `timetable/views.py`, create the `timetable` view that holds the schedule data and renders the template.

### Step 6: Configure the URLs
- Create `timetable/urls.py` with the route `''` pointing to the `timetable` view.
- Include it in `timetable_project/urls.py` using `include('timetable.urls')`.

### Step 7: Create the template
Create `timetable/templates/timetable/timetable.html` with an HTML table showing days, periods, break and lunch.

### Step 8: Run the server
```bash
python manage.py runserver
```
Open **http://127.0.0.1:8000/** in the browser.

### Step 9: Push the code to GitHub
```bash
git add .
git commit -m "Add Django semester timetable"
git push origin main
```

### Step 10: Deploy the website
The website was deployed on PythonAnywhere.

## Project Structure
```
<repo-name>/
├── manage.py
├── timetable_project/
│   ├── settings.py
│   └── urls.py
├── timetable/
│   ├── views.py
│   ├── urls.py
│   └── templates/timetable/
│       └── timetable.html
└── output/
    └── (screenshots)
```

## Output

### Timetable Page
![Timetable](output/timetable.png)

## Links
- **Live Website:** https://<username>.pythonanywhere.com
- **GitHub Repository:** https://github.com/<your-username>/<repo-name>

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
