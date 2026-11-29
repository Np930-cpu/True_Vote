# TrueVote3 – Secure E-Voting System

A secure and transparent electronic voting platform built using Python and Django, with voter verification and blockchain technology to improve election security, transparency, and trust.

## 🚀 Project Overview

TrueVote3 aims to modernize the traditional voting process by providing a digital platform where eligible voters can participate in elections securely.

The system focuses on voter authentication, election management, vote integrity, and fraud prevention.

## ✨ Key Features

- **Voter Authentication:** Secure voter registration and login.
- **Voter Verification:** Verify voter identities before allowing participation.
- **Election Management:** Create, manage, and monitor elections.
- **Secure Voting:** Allow authenticated voters to cast their votes.
- **Fraud Detection:** Identify potentially suspicious voting activities.
- **Blockchain Integration:** Maintain tamper-resistant voting records.
- **Vote Integrity:** Prevent unauthorized vote modification and duplicate voting.
- **Admin Dashboard:** Manage voters, elections, and voting activities.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Django | Web framework |
| MySQL | Database management |
| Blockchain | Vote integrity and transparency |
| HTML, CSS, JavaScript | Frontend development |

## 🏗️ Project Architecture

The application follows a modular architecture:

1. **User Layer:** Voters and administrators interact with the application.
2. **Authentication Layer:** Handles registration, login, and voter verification.
3. **Election Management Layer:** Manages elections and candidate information.
4. **Voting Layer:** Handles vote submission and validation.
5. **Security Layer:** Supports fraud detection and vote integrity.
6. **Database Layer:** Stores application and election data.

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd TrueVote3
```

### 2. Create a Virtual Environment

```bash
python -m venv env
```

### 3. Activate Virtual Environment

Windows:

```bash
env\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Database

Configure your MySQL database credentials in Django's `settings.py`.

### 6. Apply Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### 7. Run Development Server

```bash
python manage.py runserver
```

Open:

`http://127.0.0.1:8000/`

## 🔐 Security Considerations

- Authentication and authorization.
- Prevention of duplicate voting.
- Secure handling of voter information.
- Protection against unauthorized vote modification.
- Auditability of election records.

## 🎯 Project Objectives

- Make electronic voting more accessible.
- Improve election transparency.
- Reduce opportunities for fraudulent voting.
- Maintain the integrity of voting records.
- Provide efficient election administration.

## 👨‍💻 Author

**Your Name**

GitHub: https://github.com/Np930-cpu

---

⭐ If you find this project interesting, consider giving it a star!
