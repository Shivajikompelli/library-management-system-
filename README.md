# Library Management System

A comprehensive Django-based Library Management System with a modern Bootstrap 5.3.3 UI, designed to streamline library operations for both administrators and students.

## Features

### Admin Features
- **Book Management**: Add, view, and delete books with details like name, author, ISBN, and category
- **Student Management**: View all registered students
- **Book Issuance**: Issue books to students with automatic expiry date calculation
- **Issued Books Tracking**: Monitor all issued books with fine calculation for overdue returns
- **Secure Admin Portal**: Dedicated login system for administrators

### Student Features
- **Registration**: Easy student registration with profile image upload
- **Profile Management**: View and edit personal information
- **Book Tracking**: View issued books with due dates and fines
- **Password Management**: Secure password change functionality
- **Responsive Interface**: Mobile-friendly design

### System Features
- **Fine Calculation**: Automatic ₹5 per day fine for overdue books (14-day return period)
- **Modern UI**: Bootstrap 5.3.3 with Bootstrap Icons for enhanced user experience
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Data Tables**: Interactive tables with export functionality (CSV, Excel, PDF)
- **Image Upload**: Student profile image management

## Technologies Used

- **Backend**: Django 3.x/4.x
- **Frontend**: HTML5, CSS3, Bootstrap 5.3.3, Bootstrap Icons
- **Database**: SQLite (default), easily configurable for PostgreSQL/MySQL
- **JavaScript**: jQuery, DataTables for enhanced table functionality
- **Python**: 3.8+

## Installation

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)
- Git

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd online
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   # On Windows
   venv\Scripts\activate
   # On macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run database migrations**
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

5. **Create superuser (admin)**
   ```bash
   python manage.py createsuperuser
   ```

6. **Run the development server**
   ```bash
   python manage.py runserver
   ```

7. **Access the application**
   - Open your browser and go to `http://127.0.0.1:8000/`
   - Admin login: Use the superuser credentials
   - Student registration: Available on the homepage

## Usage

### For Administrators
1. Login using admin credentials at `/admin_login/`
2. Add books via the "Books" dropdown > "Add Books"
3. View all books and students from the navigation menu
4. Issue books to students via "Issue Book" > "Issue A Book"
5. Monitor issued books and fines

### For Students
1. Register as a student from the homepage
2. Login at `/student_login/`
3. View and edit profile information
4. Check issued books and due dates
5. Change password if needed

## Project Structure

```
online/
├── db.sqlite3                    # SQLite database
├── manage.py                     # Django management script
├── library/                      # Main Django app
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── forms.py
│   ├── models.py
│   ├── tests.py
│   ├── urls.py
│   ├── views.py
│   ├── media/                    # Uploaded images
│   ├── migrations/               # Database migrations
│   ├── static/                   # Static files (images)
│   └── templates/                # HTML templates
│       ├── basic.html
│       ├── admin_navbar.html
│       ├── student_navbar.html
│       ├── index.html
│       ├── add_book.html
│       ├── admin_login.html
│       ├── change_password.html
│       ├── edit_profile.html
│       ├── issue_book.html
│       ├── profile.html
│       ├── student_issued_books.html
│       ├── student_login.html
│       ├── student_registration.html
│       ├── view_books.html
│       ├── view_issued_book.html
│       └── view_students.html
└── LibraryManagementSystem/      # Django project settings
    ├── __init__.py
    ├── asgi.py
    ├── settings.py
    ├── urls.py
    └── wsgi.py
```

## Development

### Setting up Development Environment

1. Follow the installation steps above
2. Install additional development dependencies if needed
3. Use Django's development server for testing

### Key Models

- **Book**: Stores book information (name, author, ISBN, category)
- **Student**: User model extension with additional fields (phone, branch, roll_no, image)
- **IssuedBook**: Tracks book issuances with dates and fines

### Customization

- **Styling**: Modify Bootstrap classes in templates or add custom CSS
- **Functionality**: Extend views and models as needed
- **Database**: Configure different database backends in `settings.py`

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support or questions, please open an issue in the repository or contact the development team.

---

**Note**: This system is designed for educational purposes and small to medium-sized libraries. For production use, consider additional security measures and performance optimizations.
