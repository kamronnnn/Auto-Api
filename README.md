# Auto-Api

A Django REST Framework car catalog API built as part of a Python/Django learning course.

## About this project
`Auto-Api` is a backend API for managing car data. It was created as a course exercise ("6 - dars UV") to practice Django REST Framework (DRF), database modeling, and REST endpoints. It is one of several API projects in this account and represents an early stage of backend practice.

This project is preserved as part of my learning journey and is not intended as a production product.

## Tech stack
- Python
- Django
- Django REST Framework (DRF)
- SQLite (development database)

## Models
- `Brand` — car brand (name, created)
- `Color` — color (name, created)
- `Car` — car (name, price, year, engine_type, created, brand FK, color FK)

## API endpoints
All API routes are mounted under `api/v1/`:
- `GET/POST /api/v1/brand/` — list/create brands
- `GET/PUT/DELETE /api/v1/brand/<pk>/` — brand detail
- `GET/POST /api/v1/color/` — list/create colors
- `GET/PUT/DELETE /api/v1/color/<pk>/` — color detail
- `GET/POST /api/v1/car/` — list/create cars
- `GET/PUT/DELETE /api/v1/car/<pk>/` — car detail

## Getting started
This is a standard Django project. The project code lives inside the `6 - dars UV/autosalon/` folder.

```bash
# Clone the repository
git clone https://github.com/kamronnnn/Auto-Api.git
cd Auto-Api

# Enter the project folder
cd "6 - dars UV/autosalon"

# Create and activate a virtual environment
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate

# Install dependencies
pip install django djangorestframework

# Apply migrations
python manage.py migrate

# Run the development server
python manage.py runserver
```

Then open `http://127.0.0.1:8000/admin/` (Django admin) or `http://127.0.0.1:8000/api/v1/` for the API.

> Note: this repository was committed as a single course snapshot and does not include a `requirements.txt` or `.gitignore`. Install Django and DRF manually as shown above.

---
*Learning project — part of a Python/Django backend progression. Original repository name preserved.*