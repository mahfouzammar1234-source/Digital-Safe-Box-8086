# 🔐 Digital Safe Box System (8086 Assembly)

A secure digital safe system developed using **8086 Assembly Language** on **EMU8086**.  
The project provides password authentication, password recovery, security questions, super password access, and a menu-driven interface for managing the security system.

---

## 📌 Overview

The Digital Safe Box System is a security application written entirely in Assembly Language.

It simulates a protected digital safe where users must authenticate themselves before accessing the system. The application includes multiple security layers such as password verification, security questions, attempt limitation, password recovery, and administrator access.

This project demonstrates low-level programming concepts, modular programming, memory manipulation, and DOS interrupt services.

---

## ✨ Features

- 🔐 Password Authentication
- 🔑 Super Password Access
- ❓ Security Question Verification
- 🔄 Password Recovery
- ✏️ Change Password
- ❓ Change Security Question
- 🚫 Attempt Counter
- 📋 Interactive Menu
- ⚙️ Modular Procedures
- 💻 DOS Interrupt Based Interface

---

## 🏗️ System Workflow

```text
Start Program
      │
      ▼
 Login Screen
      │
      ▼
Password Verification
      │
      ├──────────────┐
      │              │
Correct         Wrong Password
      │              │
      ▼              ▼
 Main Menu     Attempt Counter
      │              │
      ▼              ▼
System Features   Lock After Limit
```

---

## 🛠️ Technologies Used

- 8086 Assembly Language
- EMU8086
- DOS Interrupts (INT 21H)
- Procedures
- Memory Variables
- Conditional Branching
- Loops

---

## 📂 Project Structure

```text
Digital-Safe-Box-8086/
│
├── Code/
│   └── SafeBox.asm
│
├── images/
│
├── README.md
│
├── .gitignore
│
└── LICENSE
```

---

## ▶️ How to Run

1. Open the project using **EMU8086**.
2. Compile the Assembly source code.
3. Run the executable.
4. Login using the configured password.
5. Explore the available security features.

---

## 💡 Features Included

- Password Authentication
- Security Question
- Password Recovery
- Super Password
- Change Password
- Change Security Question
- Attempt Limitation
- Interactive Menu System

---

## 📈 Future Improvements

- Hide password characters with '*'
- Save passwords permanently to a file
- Encrypt stored passwords
- Better user interface
- Support multiple users

---

## 👨‍💻 Author

**Mahfouz Ashraf Ammar**

AI Engineering Student  
Faculty of Engineering  
Tanta University