# HealTech 🏥

<div align="center">

![HealTech Logo](https://img.shields.io/badge/HealTech-Pharmacy%20Management-blue?style=for-the-badge)

**A Comprehensive Pharmacy Dispensing Management System**

[![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-4.0+-092E20?style=flat&logo=django&logoColor=white)](https://www.djangoproject.com/)
[![License](https://img.shields.io/badge/License-MIT-green.svg?style=flat)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat)](http://makeapullrequest.com)

[Features](#features) • [Installation](#installation) • [Usage](#usage) • [User Roles](#user-roles) • [Screenshots](#screenshots) • [Contributing](#contributing)

</div>

---

## 📋 Overview

HealTech is a robust, user-friendly Pharmacy Management System built with Python Django. The system streamlines pharmacy operations by providing role-based access control for five distinct user types: Administrator, Pharmacist, Doctor, Receptionist (Pharmacy Clerk), and Patient. From prescription management to drug dispensing and inventory control, HealTech offers comprehensive functionality for modern healthcare facilities.

## ✨ Features

### 🔐 Multi-Role Access Control
- **Five User Types**: Admin, Pharmacist, Doctor, Receptionist, Patient
- **Role-Based Permissions**: Secure access control for different functionalities
- **User Management**: Comprehensive user administration system

### 💊 Core Functionality
- **Patient Management**: Complete patient admission and records system
- **Prescription Management**: Digital prescription creation and tracking
- **Drug Inventory**: Real-time stock management and tracking
- **Drug Dispensing**: Streamlined medication dispensing workflow
- **Feedback System**: Patient-pharmacist communication channel
- **Category Management**: Organized drug categorization system

### 🎯 User-Specific Features
- **Responsive Design**: Works seamlessly across all devices
- **Intuitive Interface**: User-friendly design for easy navigation
- **Secure Authentication**: Protected login system for all user types
- **Personal Account Management**: Users can manage their own profiles

## 🚀 Installation

### Prerequisites
- Python 3.8 or higher
- pip (Python package installer)
- Virtual environment (recommended)

### Step-by-Step Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/healtech.git
   cd healtech
   ```

2. **Create a virtual environment** (recommended)
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run database migrations**
   ```bash
   python manage.py migrate
   ```

5. **Create a superuser** (optional)
   ```bash
   python manage.py createsuperuser
   ```

6. **Start the development server**
   ```bash
   python manage.py runserver
   ```

7. **Access the application**
   
   Open your browser and navigate to `http://127.0.0.1:8000/`

## 👥 User Roles

### 🔑 Default Login Credentials

#### Administrator
```
Username: admin
Password: 1234
```
**Capabilities:**
- Manage all system users
- Oversee patient admissions and records
- Control prescription management
- Manage drug categories and inventory
- Handle stock management
- Dispense medications
- Full system access

#### Pharmacist
```
Username: pharmacist1
Password: 1234
```
**Capabilities:**
- Manage medicinal drugs and inventory
- Control stock levels
- Dispense medications to patients
- Review and respond to patient feedback
- Update personal account information

#### Doctor
```
Username: doctor1
Password: 1234
```
**Capabilities:**
- Create and manage patient prescriptions
- View patient medical history
- Update personal account information

#### Receptionist (Pharmacy Clerk)
```
Username: pharmacyclerk1
Password: 1234
```
**Capabilities:**
- Manage patient admissions
- Register new patients
- Update patient records
- Manage personal account information

#### Patient
```
Username: patient1
Password: 1234
```
**Capabilities:**
- View personal medications and prescriptions
- Provide feedback to pharmacists
- Track medication history
- Manage personal account information

## 📸 Screenshots

<div align="center">

### Admin Dashboard
<img src="screenshot/Admin%20Login.png" width="800" alt="Admin Dashboard"/>

### Pharmacist Interface
<img src="screenshot/Pharmacist.png" width="800" alt="Pharmacist Interface"/>

### Login Screens
<table>
  <tr>
    <td><img src="screenshot/Doctor%20Login.png" width="260" alt="Doctor Login"/></td>
    <td><img src="screenshot/Receptionist%20Login.png" width="260" alt="Receptionist Login"/></td>
    <td><img src="screenshot/Patient%20login.png" width="260" alt="Patient Login"/></td>
  </tr>
</table>

</div>

## 💡 Usage Tips

### For Easy Form Filling
When registering new patients, the system includes form validations to ensure data integrity. For testing purposes, you can use the **Fake Filler** Chrome extension to populate forms quickly.

📥 [Download Fake Filler Extension](https://chrome.google.com/webstore/detail/fake-filler/bnjjngeaknajbdcgpfkgnonkmififhfo)

### Best Practices
- Always use secure passwords in production environments
- Regularly backup your database
- Keep dependencies updated
- Review user permissions periodically
- Monitor stock levels for critical medications

## 🛠️ Technology Stack

- **Backend**: Django (Python Web Framework)
- **Database**: SQLite (default) - can be configured for PostgreSQL, MySQL
- **Frontend**: HTML, CSS, JavaScript, Bootstrap
- **Authentication**: Django Auth System



## 🤝 Contributing

We welcome contributions to HealTech! Here's how you can help:

1. **Fork the repository**
2. **Create a feature branch** (`git checkout -b feature/AmazingFeature`)
3. **Commit your changes** (`git commit -m 'Add some AmazingFeature'`)
4. **Push to the branch** (`git push origin feature/AmazingFeature`)
5. **Open a Pull Request**

### Contribution Guidelines
- Follow PEP 8 style guide for Python code
- Write clear commit messages
- Update documentation for new features
- Add tests for new functionality
- Ensure all tests pass before submitting PR

## 🐛 Bug Reports

Found a bug? Please open an issue with:
- Clear description of the problem
- Steps to reproduce
- Expected vs actual behavior
- Screenshots (if applicable)
- Environment details (OS, Python version, Django version)

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Authors

- **Your Name** - *Initial work* - [YourGitHub](https://github.com/yourusername)

## 🙏 Acknowledgments

- Django documentation and community
- Contributors who have helped improve this project
- Healthcare professionals who provided domain expertise

## 📞 Support

For support and queries:
- **Email**: support@healtech.com
- **Issues**: [GitHub Issues](https://github.com/yourusername/healtech/issues)
- **Documentation**: [Wiki](https://github.com/yourusername/healtech/wiki)

## 🔮 Roadmap

- [ ] Integration with external pharmacy APIs
- [ ] Mobile application development
- [ ] Advanced reporting and analytics
- [ ] Automated inventory alerts
- [ ] Multi-language support
- [ ] Telemedicine integration
- [ ] Barcode scanning for medications
- [ ] Insurance claim processing

---

<div align="center">

[⬆ Back to Top](#healtech-)

</div>
