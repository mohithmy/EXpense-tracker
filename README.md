# Expense Tracker (ETracker)

A comprehensive Django-based web application for tracking personal income and expenses with detailed analytics and visualizations.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Database Models](#database-models)
- [API Endpoints](#api-endpoints)
- [Screenshots](#screenshots)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Overview

ETracker is a full-featured expense tracking application that helps users manage their finances by recording income and expenses, categorizing transactions, and providing insightful analytics through charts and statistics. The application includes user authentication, profile management, and various reporting features.

## ✨ Features

### Core Functionality
- **User Authentication**
  - User registration with profile creation
  - Secure login/logout
  - Password reset functionality via email

- **Expense Management**
  - Add income and expense entries
  - Categorize transactions (Food, Travel, Shopping, Necessities, Entertainment, Other)
  - Edit and delete existing entries
  - Date-based filtering and search

- **Analytics & Reports**
  - Weekly expense statistics
  - Monthly expense statistics
  - Yearly expense overview
  - Interactive charts and visualizations
  - Category-wise expense breakdown

- **Profile Management**
  - User profile with profession selection
  - Income and savings tracking
  - Profile image upload
  - Profile editing capabilities

- **Data Visualization**
  - Expense charts by category
  - Weekly, monthly, and yearly reports
  - Visual representation of spending patterns

## 🛠 Technology Stack

- **Backend Framework**: Django 3.0.5
- **Database**: SQLite3
- **Frontend**: HTML, CSS, JavaScript
- **Libraries**:
  - Bootstrap 4 (for UI components)
  - DataTables (for data tables)
  - Font Awesome (for icons)
  - Chart.js (for visualizations)

## 📁 Project Structure

```
Etracker-main/
├── ExpenseTracker/          # Main Django project directory
│   ├── __init__.py
│   ├── settings.py          # Django settings
│   ├── urls.py              # Main URL configuration
│   ├── wsgi.py
│   └── asgi.py
├── home/                    # Main application
│   ├── models.py            # Database models
│   ├── views.py             # View functions
│   ├── urls.py              # App URL patterns
│   ├── admin.py
│   └── migrations/          # Database migrations
├── templates/                # HTML templates
│   ├── base.html
│   └── home/
│       ├── index.html       # Dashboard
│       ├── login.html
│       ├── register.html
│       ├── addmoney.html
│       ├── profile.html
│       ├── charts.html
│       ├── stats.html
│       ├── weekly.html
│       └── ...
├── static/                   # Static files
│   ├── css/                 # Stylesheets
│   ├── javascript/          # JavaScript files
│   └── img/                 # Images
├── db.sqlite3               # SQLite database
└── manage.py                # Django management script
```

## 🚀 Installation

### Prerequisites
- Python 3.7 or higher
- pip (Python package manager)

### Steps

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Etracker-main
   ```

2. **Create a virtual environment** (recommended)
   ```bash
   python -m venv venv
   
   # On Windows
   venv\Scripts\activate
   
   # On Linux/Mac
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install django==3.0.5
   pip install pillow  # For image handling
   ```

4. **Run migrations**
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

5. **Create a superuser** (optional, for admin access)
   ```bash
   python manage.py createsuperuser
   ```

6. **Run the development server**
   ```bash
   python manage.py runserver
   ```

7. **Access the application**
   - Open your browser and navigate to `http://127.0.0.1:8000/`

## ⚙️ Configuration

### Email Configuration (for password reset)

Edit `ExpenseTracker/settings.py` to configure email settings:

```python
EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
EMAIL_HOST = 'smtp.gmail.com'
EMAIL_PORT = 587
EMAIL_USE_TLS = True
EMAIL_HOST_USER = 'your-email@gmail.com'
EMAIL_HOST_PASSWORD = 'your-app-password'
```

**Note**: For Gmail, you'll need to use an App Password instead of your regular password.

### Security Settings

Before deploying to production:
- Change `SECRET_KEY` in `settings.py`
- Set `DEBUG = False`
- Configure `ALLOWED_HOSTS`
- Use a production database (PostgreSQL, MySQL, etc.)

## 💻 Usage

### Registration
1. Navigate to the registration page
2. Fill in your details:
   - Username (max 15 characters, alphanumeric only)
   - First name and Last name
   - Email address
   - Profession (Employee, Business, Student, Other)
   - Income and Savings
   - Password (must match confirmation)

### Adding Expenses/Income
1. Log in to your account
2. Click on "Add Money" in the sidebar
3. Select "Expense" or "Income"
4. Enter the amount
5. Select a category
6. Choose the date
7. Submit the form

### Viewing Statistics
- **Weekly Stats**: View expenses for the last 7 days
- **Monthly Stats**: View expenses for the last 30 days
- **Charts**: Visual representation of expenses by category
- **Tables**: Detailed list of all transactions with date filtering

### Profile Management
1. Navigate to "Profile" from the sidebar
2. Click "Edit Profile" to modify:
   - Personal information
   - Profession
   - Income
   - Savings
   - Profile picture

## 🗄 Database Models

### Addmoney_info
Stores income and expense transactions:
- `user`: Foreign key to User
- `add_money`: Choice field (Expense/Income)
- `quantity`: Amount (BigInteger)
- `Date`: Transaction date
- `Category`: Choice field (Food, Travel, Shopping, Necessities, Entertainment, Other)

### UserProfile
Extended user profile information:
- `user`: OneToOne relationship with User
- `profession`: Choice field (Employee, Business, Student, Other)
- `Savings`: Integer field
- `income`: BigInteger field
- `image`: Profile image

## 🔗 API Endpoints

### Authentication
- `GET/POST /` - Login page
- `POST /handlelogin/` - User login
- `GET /register/` - Registration page
- `POST /handleSignup/` - User registration
- `GET /handleLogout/` - User logout
- `GET /reset_password/` - Password reset request

### Expense Management
- `GET /index/` - Dashboard (expense list)
- `GET /addmoney/` - Add expense/income form
- `POST /addmoney_submission/` - Submit new transaction
- `GET /expense_edit/<id>/` - Edit expense form
- `POST /<id>/addmoney_update/` - Update expense
- `GET /expense_delete/<id>/` - Delete expense

### Analytics
- `GET /stats/` - Monthly statistics
- `GET /weekly/` - Weekly statistics
- `GET /charts/` - Expense charts
- `GET /tables/` - Expense table
- `GET /search/` - Search expenses by date range
- `GET /expense_month/` - Monthly expense data (JSON)
- `GET /expense_week/` - Weekly expense data (JSON)
- `GET /info_year/` - Yearly expense data (JSON)

### Profile
- `GET /profile/` - User profile
- `GET /<id>/profile_edit/` - Edit profile form
- `POST /<id>/profile_update/` - Update profile

## 📊 Features in Detail

### Expense Categories
- **Food**: Dining and grocery expenses
- **Travel**: Transportation and travel costs
- **Shopping**: Retail purchases
- **Necessities**: Essential items
- **Entertainment**: Leisure activities
- **Other**: Miscellaneous expenses

### Statistics Calculation
- **Total Expenses**: Sum of all expense transactions
- **Total Income**: Sum of all income transactions
- **Balance**: Savings + Income - Expenses
- **Category Breakdown**: Expenses grouped by category

## 🔒 Security Features

- CSRF protection enabled
- Password validation
- Session-based authentication
- User-specific data isolation
- Secure password hashing

## 🐛 Known Issues

- Email configuration needs to be set up for password reset functionality
- Secret key is exposed in settings (should use environment variables in production)

## 🔮 Future Enhancements

- Export data to CSV/Excel
- Budget setting and alerts
- Recurring expense tracking
- Multi-currency support
- Mobile app version
- Data backup and restore

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the MIT License.

## 👨‍💻 Author

Developed as a Django expense tracking application.

## 📞 Support

For issues, questions, or contributions, please open an issue on the repository.

---

**Note**: This application is built for educational and personal use. For production deployment, ensure proper security configurations and use a production-grade database.

