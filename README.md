# Content_management_system

A web-based File Manager application developed using Python and Django. The application provides a centralized platform for managing files and documents through a web interface.

## Features

- File management system
- File upload and storage
- Media file handling
- Organized file storage
- Django-based backend
- SQLite database integration
- Static file management

## Tech Stack

- **Backend:** Python, Django
- **Database:** SQLite3
- **Frontend:** HTML, CSS, JavaScript
- **File Storage:** Django Media Storage

## Project Structure

```text
filemanager/
│
├── filemanager/       # Main Django application
├── files/             # File management application
├── media/             # Uploaded files
├── staticfiles/       # Static assets
├── db.sqlite3         # Database
├── manage.py          # Django management script
├── requirements.txt   # Python dependencies
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/ansarkp100/Django-File-Manager.git
cd Django-File-Manager
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

### 3. Activate Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Apply Migrations

```bash
python manage.py migrate
```

### 6. Run the Development Server

```bash
python manage.py runserver
```

Open your browser:

```text
http://127.0.0.1:8000/
```

## Configuration

For production deployment, configure the following:

- Django secret key
- Database settings
- Allowed hosts
- Media and static file settings
- Debug mode

Never upload sensitive environment variables or credentials to GitHub.

## Author

**K ANSAR**

- GitHub: https://github.com/ansarkp100
- Portfolio: https://ansarkp10.github.io/
- Projects Portfolio: https://akprojecthub.github.io/

---

If you find this project useful, consider giving the repository a star!
