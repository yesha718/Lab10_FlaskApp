# Appendix: Lab Manual 10 Procedures & Additional Exercises

## Procedure 1: Set Up the Project Environment
- **Manual:** Create `flask_app`, set up and activate a virtual environment (`venv`), install `Flask`, `Flask-WTF`, `Flask-SQLAlchemy`, `Flask-Login`, and `email-validator`, and freeze packages to `requirements.txt`.
- **Exercise 1 (Role-Based Student Management System):** Uses standard Python `functools.wraps` alongside `@login_required` to restrict admin actions (`add_student`, `delete_student`) to `role == 'admin'`.
- **Exercise 2 (Profile Management with Image Upload):** Uses Flask-WTF `FileField` / `FileAllowed` and Werkzeug's `secure_filename`, checking file extensions and image header bytes without extra dependencies.

## Procedure 2: Create Project Structure and Base Files
- **Manual:** Create `templates`, `static/images`, and `static/css` along with `app.py`, `models.py`, `forms.py`, `requirements.txt`, and HTML templates (`base.html`, `home.html`, `about.html`, `contact.html`, `login.html`, `register.html`, `students.html`, plus `404.html`).
- **Exercise 1:** Update `templates/students.html` so student creation and delete controls render only for `current_user.role == 'admin'`.
- **Exercise 2:** Ensure `static/uploads` (`UPLOAD_FOLDER`) exists for profile images and add `templates/dashboard.html`.

## Procedure 3: Add a Logo (Static Image)
- **Manual:** Place the logo file in `static/images/` (referenced as `images/TUP.png`) and render it via `url_for('static', filename=...)`.
- **Exercise 1 & 2:** Keep shared layout/logo assets in `static/` and `templates/base.html`; for Exercise 2, store user profile uploads separately under `static/uploads/`.

## Procedure 4: Add Basic CSS for Styling
- **Manual:** Define layout, typography, colors, hover styles, and form spacing in `static/css/style.css`.
- **Exercise 1 & 2:** Reuse `static/css/style.css` across `students.html` and `dashboard.html`.

## Procedure 5: Filling in HTML Templates
- **Manual:** Use Jinja2 inheritance (`{% extends 'base.html' %}`, `{% block title %}`, `{% block content %}`), `url_for()`, `get_flashed_messages()`, and `current_user.is_authenticated`.
- **Exercise 1:** Conditionally show add/delete controls when `current_user.role == 'admin'` and display flashed permission warnings.
- **Exercise 2:** Add `enctype="multipart/form-data"` on the form in `dashboard.html` and display the uploaded picture with `url_for('static', filename='uploads/' + user.image_filename)`.

## Procedure 6: Define Models in models.py (and Appendix B Context)
- **Manual:** Initialize `db = SQLAlchemy()`, define `User(UserMixin, db.Model)` and `Student(db.Model)`, and initialize tables inside `with app.app_context(): db.create_all()`.
- **Exercise 1:** Add a `role` column (`'viewer'` or `'admin'`, default `'viewer'`) to `User`.
- **Exercise 2:** Add `display_name` and `image_filename` columns to `User`.

## Procedure 7: Create Forms in forms.py
- **Manual:** Subclass `FlaskForm` and define `RegisterForm` and `LoginForm` with validators (`InputRequired`, `Email`, `Length`).
- **Exercise 1:** Add `role = SelectField('Role', choices=[('viewer', 'Viewer'), ('admin', 'Admin')], default='viewer')` to `RegisterForm`.
- **Exercise 2:** Add `ProfileForm` with `display_name` (`StringField`) and `profile_pic` (`FileField` with `FileAllowed(['jpg', 'jpeg', 'png'], ...)`).

## Procedure 8: Create the Main Flask App (app.py)
- **Manual:** Configure `SECRET_KEY`, `SQLALCHEMY_DATABASE_URI` (`sqlite:///` + `app.instance_path` + `'app.db'`), `LoginManager`, `@login_manager.user_loader`, password hashing (`generate_password_hash` / `check_password_hash`), `@login_required` routes, and `404` error handling.
- **Exercise 1:** Assign `role` on registration, log role status on login, and enforce `current_user.role == 'admin'` on `/add-student` and `/delete-student/<int:id>`.
- **Exercise 2:** Query user by `current_user.id`, validate extension and image header bytes, generate a safe filename with `secure_filename`, save to `static/uploads/`, update `display_name` and `image_filename`, and flash a confirmation message.

## Procedure 9: Run the Flask Web App in Terminal (VS Code)
- **Manual:** Open the terminal in the project folder, activate `(venv)`, run `python app.py` (or `py app.py`), and view `http://127.0.0.1:5000/` in a browser.
- **Exercise 1 & 2:** Run from the active `(venv)` terminal; if model columns change, remove or use a separate SQLite database file in `instance/` so tables match the updated model.
