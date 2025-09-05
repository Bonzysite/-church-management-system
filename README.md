# 🏛️ Church Management System

**The Church of Pentecost - Teshie District Amazing Grace Temple**

A comprehensive web-based church management system built with PHP, MySQL, and Bootstrap 5. This system provides complete functionality for managing church members, services, events, finances, and more.

## ✨ Features

### 👥 Member Management
- Add, edit, and delete church members
- Member profiles with contact information
- Membership status tracking
- Member search and filtering

### ⛪ Service Management
- Schedule church services
- Service types (Sunday Service, Bible Study, Prayer Meeting, etc.)
- Service attendance tracking
- Service history and reports

### 📅 Event Management
- Create and manage church events
- Event registration system
- Event types and categories
- Event scheduling and reminders

### 💰 Financial Management
- Track tithes and offerings
- Financial transaction recording
- Income and expense management
- Financial reports and analytics

### 📊 Reports & Analytics
- Member statistics
- Financial summaries
- Attendance reports
- Custom report generation

### 🔐 User Authentication
- Secure login system
- Password reset functionality
- User profile management
- Role-based access control

## 🚀 Installation

### Prerequisites
- PHP 7.4 or higher
- MySQL 5.7 or higher
- Apache/Nginx web server
- XAMPP/WAMP/LAMP (recommended for local development)

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/church-management-system.git
   cd church-management-system
   ```

2. **Database Setup**
   - Create a MySQL database named `church_management`
   - Import the database schema from `database/schema.sql`
   - Update database credentials in `config/database.php`

3. **Configuration**
   - Copy `config/config.example.php` to `config/config.php`
   - Update site settings in `config/config.php`

4. **Web Server Setup**
   - Place the project in your web server's document root
   - Ensure proper file permissions
   - Access via `http://localhost/church-management-system`

5. **Initial Setup**
   - Visit `setup.php` to initialize the system
   - Default admin credentials:
     - Username: `admin`
     - Password: `password`

## 📁 Project Structure

```
church-management-system/
├── assets/
│   ├── css/
│   │   └── style.css
│   └── images/
│       └── logo.jpg
├── config/
│   ├── config.php
│   └── database.php
├── database/
│   └── schema.sql
├── includes/
│   ├── auth.php
│   ├── member.php
│   ├── service.php
│   ├── event.php
│   ├── finance.php
│   └── password_reset.php
├── pages/
│   ├── login.php
│   ├── dashboard.php
│   ├── members.php
│   ├── services.php
│   ├── events.php
│   ├── finances.php
│   ├── reports.php
│   └── profile.php
├── .gitignore
└── README.md
```

## 🎯 Usage

### Login
1. Navigate to the login page
2. Use the default admin credentials or create a new account
3. Access the dashboard upon successful login

### Managing Members
1. Go to Members section
2. Click "Add New Member" to register new members
3. Edit member information as needed
4. Track member status and attendance

### Scheduling Services
1. Navigate to Services section
2. Create new service schedules
3. Set service types and times
4. Track service attendance

### Financial Management
1. Access Finances section
2. Record tithes, offerings, and expenses
3. Generate financial reports
4. Track church finances

## 🔧 Configuration

### Database Configuration
Update `config/database.php` with your database credentials:

```php
<?php
define('DB_HOST', 'localhost');
define('DB_NAME', 'church_management');
define('DB_USER', 'your_username');
define('DB_PASS', 'your_password');
?>
```

### Site Configuration
Update `config/config.php` with your site settings:

```php
<?php
define('SITE_NAME', 'Church Management System');
define('CHURCH_NAME', 'The Church of Pentecost - Teshie District Amazing Grace Temple');
define('SITE_URL', 'http://localhost/church-management-system');
?>
```

## 🛡️ Security Features

- Password hashing using PHP's `password_hash()`
- SQL injection prevention with prepared statements
- Session management and timeout
- CSRF protection
- Input validation and sanitization

## 🎨 UI/UX Features

- Responsive Bootstrap 5 design
- Professional church branding
- Intuitive navigation
- Mobile-friendly interface
- Modern card-based layout
- Interactive forms and modals

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Internet Explorer 11+

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- The Church of Pentecost - Teshie District Amazing Grace Temple
- Bootstrap 5 for the UI framework
- Font Awesome for icons
- PHP community for best practices

## 📞 Support

For support and questions, please contact:
- Email: support@churchmanagement.com
- Phone: +233 XX XXX XXXX
- Address: Teshie District, Accra, Ghana

---

**Built with ❤️ for The Church of Pentecost - Teshie District Amazing Grace Temple**