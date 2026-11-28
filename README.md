# My Blogs - FastAPI
My Blogs is a full-stack blogging application built with FastAPI. Users can register, log in, write and manage their own blog posts, and customize their profile. It provides both server-rendered web pages and a REST API, using asynchronous database operations with PostgreSQL and AWS S3 for profile picture storage.

---

## ✨ Features

- Authentication: User registration and login using JWT access tokens, with Argon2 password hashing.
- Blog Posts: Create, read, update and delete posts. Only the author can edit or delete a post.
- Account Management: Update username and email, change password or delete the account.
- Password Reset: Reset link sent by email in the background, using an expiring token that is stored as a hash.
- Profile Pictures: Images are cropped to 300×300, converted to JPEG using Pillow and uploaded to AWS S3 (max 5 MB).
- Pagination: "Load More" on the home page and user posts pages.
- UI: Bootstrap-based pages with Light, Dark and Auto themes, and custom error pages.

---

## 🛠️ Tech Stack

- Backend: Python, FastAPI, Pydantic
- Database: PostgreSQL, SQLAlchemy (async), Psycopg, Alembic
- Frontend: Jinja2, HTML, CSS, JavaScript, Bootstrap
- Authentication: PyJWT, pwdlib (Argon2)
- Services: AWS S3 (Boto3), SMTP email (aiosmtplib)
- Testing: Pytest, HTTPX, Moto (mock AWS)
