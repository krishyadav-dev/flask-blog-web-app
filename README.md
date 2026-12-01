# Flask Blog Web App

A multi-user blog built with Flask. Visitors can read posts, registered users can comment, and the admin can write, edit and delete posts with a rich-text editor. It runs on SQLite locally and on PostgreSQL in production, and it is deployed on Render with Gunicorn.

Built for Day 71 of *100 Days of Code: The Complete Python Pro Bootcamp*.

## Features

- **Accounts:** register, log in and log out with Flask-Login. Passwords are hashed with Werkzeug (PBKDF2-SHA256).
- **Posts:** the home page lists every post, and each post has its own page with title, subtitle, header image, author and date.
- **Admin-only editing:** the first registered user (id `1`) is the admin and is the only one who can create, edit or delete posts. Anyone else gets a `403`.
- **Rich text:** post bodies and comments use CKEditor.
- **Comments:** logged-in users can comment on posts, and each comment shows the commenter's Gravatar.
- **Styling:** Bootstrap 5 through Bootstrap-Flask, based on the Start Bootstrap "Clean Blog" theme.

## Tech stack

| Layer      | Tools                                                    |
|------------|----------------------------------------------------------|
| Backend    | Flask 3, Flask-Login, Flask-WTF / WTForms                |
| Database   | SQLAlchemy 2 + Flask-SQLAlchemy (SQLite or PostgreSQL via `psycopg`) |
| Frontend   | Jinja2 templates, Bootstrap 5, Flask-CKEditor, Flask-Gravatar |
| Deployment | Gunicorn on Render                                       |

## Project structure

```
├── main.py            # App setup, database models and routes
├── forms.py           # WTForms: post, register, login, comment
├── templates/         # Jinja2 templates (header/footer partials + pages)
├── static/            # CSS, JS, favicon and background images
├── requirements.txt
├── Procfile           # web: gunicorn main:app
└── LICENSE
```

## Running locally

**Prerequisites:** Python 3.10 or newer.

1. **Clone the repo**

   ```bash
   git clone https://github.com/krishyadav-dev/flask-blog-web-app.git
   cd flask-blog-web-app
   ```

2. **Create and activate a virtual environment**

   ```bash
   python -m venv .venv
   # macOS / Linux
   source .venv/bin/activate
   # Windows
   .venv\Scripts\activate
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Set environment variables**

   | Variable    | Required | Description |
   |-------------|----------|-------------|
   | `FLASH_KEY` | Yes      | Flask `SECRET_KEY`, used for sessions and CSRF protection. |
   | `DB_URI`    | No       | Database URL. Defaults to `sqlite:///posts.db`, which is created in `instance/`. |

   ```bash
   # macOS / Linux
   export FLASH_KEY="a-long-random-string"
   # Windows (PowerShell)
   $env:FLASH_KEY = "a-long-random-string"
   ```

   You can generate a key with `python -c "import secrets; print(secrets.token_hex(32))"`.

5. **Start the server**

   ```bash
   python main.py
   ```

   Open <http://localhost:5002>. The tables are created on first run.

6. **Become the admin.** Register an account first. The user with id `1` gets the admin controls (new post, edit, delete).

## Deploying

The app is deployed on [Render](https://render.com) and served by Gunicorn.

1. **Create a PostgreSQL database** in the Render dashboard (**New → Postgres**). Once it's ready, copy its **Internal Database URL**.
2. **Create a Web Service** (**New → Web Service**) and connect this GitHub repo.
3. **Configure the service:**

   | Setting        | Value                             |
   |----------------|-----------------------------------|
   | Runtime        | Python 3                          |
   | Build Command  | `pip install -r requirements.txt` |
   | Start Command  | `gunicorn main:app`               |

4. **Add environment variables** under **Environment**:

   | Key         | Value |
   |-------------|-------|
   | `FLASH_KEY` | A long random string |
   | `DB_URI`    | The database URL from step 1, with `postgresql://` changed to `postgresql+psycopg://` |

   > **Note:** SQLAlchemy needs the `postgresql+psycopg://` prefix to use the psycopg 3 driver listed in `requirements.txt`. With the plain `postgresql://` prefix, it looks for `psycopg2`, which isn't installed, and the app fails to start.

5. **Deploy.** Render builds and redeploys every time you push to `main`. The tables are created on the first start.

## Routes

| Route                 | Method    | Access     | Description              |
|-----------------------|-----------|------------|--------------------------|
| `/`                   | GET       | Public     | All posts                |
| `/post/<id>`          | GET, POST | Public / users | View a post; logged-in users can comment |
| `/register`           | GET, POST | Public     | Create an account        |
| `/login`              | GET, POST | Public     | Log in                   |
| `/logout`             | GET       | Users      | Log out                  |
| `/new-post`           | GET, POST | Admin      | Create a post            |
| `/edit-post/<id>`     | GET, POST | Admin      | Edit a post              |
| `/delete/<id>`        | GET       | Admin      | Delete a post            |
| `/about`, `/contact`  | GET       | Public     | Static pages             |

## License

Released under the [MIT License](LICENSE).
