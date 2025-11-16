# Flight Management System ✈️

**A console-based application** developed in C++ for managing flight bookings, schedules, passports, and user/admin authentication. Supports local and international destinations with features like seat booking, cancellation, and financial verification.

> **Academic Project** — Submitted by: **Azghan Ahmad**
> **Institution**: National University of Computer and Emerging Sciences (NUCES), Islamabad
> **Date**: May 2023

---

## 🚀 How to Run

This is a Visual Studio C++ project. To run:

1. Open `Project.sln` in Visual Studio.
2. Build the solution (Ctrl + Shift + B).
3. Run the executable (F5 or Debug > Start Debugging).

> **Note**: The application runs in the console. Admin and user registration/login are handled via console inputs.

---

## 👂 Project Structure

```
Flight_Management_System/
│
├── .vs/                            # Visual Studio internal files
├── x64/                            # 64-bit build outputs
│
├── Flight Management System Code.pdf # Full source code PDF (47 pages)
├── login.txt                       # User/admin login credentials storage
├── Project.sln                     # Visual Studio Solution
├── Project.vcxproj                 # Project file
├── Project.vcxproj.filters         # File filters
├── Project.vcxproj.user            # User-specific settings
├── Source.cpp                      # Main C++ source code
├── Source.txt                      # Text version of source code
├── WhatsApp Image 2023-05-06 at 13.44.13.jpeg # Project-related image/screenshot
│
├── .gitignore                      # (Recommended to add)
└── README.md                       # This file
```

---

## 🧠 Core Components & Features

| Component/Class            | Description                                                                                                                                                            |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **FlightDetails**          | Manages flight schedules, destinations (local/international), times, distances, and prices. Hard-coded schedules for 5 local cities and 25 international destinations. |
| **Passport**               | Handles passport details like number, destination type (local/international), and visa status.                                                                         |
| **Booking**                | Controls seat bookings, cancellations, and availability (max 25 seats per plane, 5 planes total).                                                                      |
| **Financial Verification** | Non-member function to verify payment details.                                                                                                                         |
| **User/Admin System**      | Registration, login, and role-based access (stored in `login.txt`).                                                                                                    |

* **Destinations**:

  * Local: Lahore, Islamabad, Peshawar, Karachi, Quetta.
  * International: USA, UK, China, Japan, Germany, France, Canada, Brazil, Russia, India, Australia, Italy, South Korea, Spain, Netherlands, Mexico, Indonesia, Turkey, Switzerland, Saudi Arabia, Thailand, Bangladesh, Algeria, Dubai, Azerbaijan.
* **Key Functionalities**:

  * Display flight schedules with times, distances, and prices (includes tax and cancellation fees).
  * Book/cancel seats with availability checks.
  * Passport and visa validation for international flights.
  * Console-based UI with menus and inputs.

---

## 🎯 Sample Usage

Welcome to Flight Management System!

Register User
Login User
Admin Login
...

[After login as user]

View Schedules
Book Flight (Enter from/to cities, check availability)
Example: Lahore to USA
Total Time: 1175 mins
Distance: 12170 Kms
Price: ~Calculated with tax
Confirm booking with passport/financial details.

---

## 🛠️ Setup & Requirements

### 1. Clone the Repository

```bash
git clone https://github.com/AzghanAhmad/flight-management-system.git
cd flight-management-system
```

### 2. Open in Visual Studio

* Install Visual Studio (Community edition is free).
* Ensure C++ workload is installed.
* Open Project.sln.

### 3. Build & Run

* Build Solution.
* Run without debugging (Ctrl + F5) for console output.

**Dependencies**: Standard C++ libraries (iostream, fstream, etc.). No external libs required.

**Data & Logic**:

* Schedules: Hard-coded in scheduleDetails() with if-else for each route.
* Price Calculation: Base = (time/60) * 20000 + 10% tax; Cancellation adds 35% fee.
* Storage: User data in login.txt; No database—file-based.
* Limits: 5 planes, 25 seats each.

**Development Notes**:

* Main Code: In Source.cpp – Includes all classes and main function.
* Enhancements: Add database integration (e.g., SQLite) or GUI (e.g., Qt).
* Bugs/Improvements: Console inputs are case-sensitive; Add error handling for invalid destinations.

---

## 🤝 Contributing

* Fork the repository
* Create a feature branch (`git checkout -b feature/new-feature`)
* Commit your changes (`git commit -m 'Add new feature'`)
* Push to the branch (`git push origin feature/new-feature`)
* Open a Pull Request

---

## ⚖️ License

MIT License – Free to use, modify, and distribute.
See LICENSE for details.

---

## 👨‍💻 Author

Azghan Ahmad
GitHub: @AzghanAhmad
NUCES FAST, Islamabad
November 16, 2025

Console-based academic project for flight booking. Not for production use.
