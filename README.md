# 🎓 Student Registration Portal

A visually rich Flask web app with SQLite storage.

## Setup & Run

```bash
# 1. Install Flask
pip install flask

# 2. Run the app
python app.py
```

## URLs
| Page              | URL                                |
|-------------------|------------------------------------|
| Registration Form | http://127.0.0.1:5000/             |
| Students Table    | http://127.0.0.1:5000/students     |

## Database
SQLite file `students.db` is auto-created on first run.

### Table: `students`
| Column     | Type    | Description             |
|------------|---------|-------------------------|
| id         | INTEGER | Auto-increment PK        |
| full_name  | TEXT    | Student's full name      |
| email      | TEXT    | Unique email address     |
| phone      | TEXT    | Phone number             |
| dob        | TEXT    | Date of birth            |
| gender     | TEXT    | Male / Female / Other    |
| course     | TEXT    | Programme enrolled in    |
| year       | TEXT    | Year of study            |
| address    | TEXT    | Residential address      |
| created_at | TEXT    | Registration date        |
