# **My Blogs - FastAPI**
My Blogs is a full-stack blogging application built with FastAPI. Users can register, log in, write and manage their own blog posts, and customize their profile. It provides both server-rendered web pages and a REST API, using asynchronous database operations with PostgreSQL and AWS S3 for profile picture storage.

---

## **✨ Features**

- **Authentication:** User registration and login using JWT access tokens, with Argon2 password hashing.
- **Blog Posts:** Create, read, update and delete posts. Only the author can edit or delete a post.
- **Account Management:** Update username and email, change password or delete the account.
- **Password Reset:** Reset link sent by email in the background, using an expiring token that is stored as a hash.
- **Profile Pictures:** Images are cropped to 300×300, converted to JPEG using Pillow and uploaded to AWS S3 (max 5 MB).
- **Pagination:** "Load More" on the home page and user posts pages.
- **UI:** Bootstrap-based pages with Light, Dark and Auto themes, and custom error pages.

---

## **▶️ Live Demo**

- Link: https://myblogs-eap4.onrender.com

---

## **🛠️ Tech Stack**

- **Backend:** Python, FastAPI, Pydantic
- **Database:** PostgreSQL, SQLAlchemy (async), Psycopg, Alembic
- **Frontend:** Jinja2, HTML, CSS, JavaScript, Bootstrap
- **Authentication:** PyJWT, pwdlib (Argon2)
- **Services:** AWS S3 (Boto3), SMTP email (aiosmtplib)
- **Testing:** Pytest, HTTPX, Moto (mock AWS)

---

## 🔗 **API Endpoints**

🔒 = Login required

### 1. Users – `/api/users`

| Method | Endpoint | Description |
|:---:|---|---|
| POST | `/api/users` | Register a new user |
| POST | `/api/users/token` | Log in and get an access token |
| GET | `/api/users/me` 🔒 | Get the current user |
| PATCH | `/api/users/me/password` 🔒 | Change password |
| POST | `/api/users/forgot-password` | Request a password reset email |
| POST | `/api/users/reset-password` | Reset password using the token |
| GET | `/api/users/{user_id}` | Get a user's public profile |
| GET | `/api/users/{user_id}/posts` | Get a user's posts |
| PATCH | `/api/users/{user_id}` 🔒 | Update username or email |
| DELETE | `/api/users/{user_id}` 🔒 | Delete account and its posts |
| PATCH | `/api/users/{user_id}/picture` 🔒 | Upload a profile picture |
| DELETE | `/api/users/{user_id}/picture` 🔒 | Remove the profile picture |

### 2. Posts – `/api/posts`

| Method | Endpoint | Description |
|:---:|---|---|
| GET | `/api/posts` | Get all posts (newest first) |
| POST | `/api/posts` 🔒 | Create a post |
| GET | `/api/posts/{post_id}` | Get a single post |
| PUT | `/api/posts/{post_id}` 🔒 | Replace a post |
| PATCH | `/api/posts/{post_id}` 🔒 | Partially update a post |
| DELETE | `/api/posts/{post_id}` 🔒 | Delete a post |

---

**Author: Krishna Thombare**
