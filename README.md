# CSE115_project
##Car Service Management System

A comprehensive Car Service Management System built in C that manages users, appointments, service assignments, billing, and receipts. This project is designed for use in automotive service centers with three user roles: Admin, Salesperson, and Customer.

This README provides an overview of the system, features, usage instructions, and file structure.

📸 Screenshots
Below are some reference images from the application UI:

screenshot 1 {https://github.com/LaskarFahad27/CSE115_project/blob/main/screenshot%201.jpg}
screenshot 2 {https://github.com/LaskarFahad27/CSE115_project/blob/main/screenshot%202.jpg}
screenshot 3 {https://github.com/LaskarFahad27/CSE115_project/blob/main/screenshot%203.jpg}

##🚗 Features

🔐 User Management
1. Customer sign‑up & login
2. Admin login with predefined credentials
3. Salesperson account creation (admin‑only)
4. View/delete user accounts

🗓 Appointment Management
1. Customers can book appointments
2. View all appointments
3. Delete and search appointments (admin)

🛠 Service Assignment
1. Salespersons/admins can assign services to booked appointments
2. Edit or delete assigned services
3. Service pricing displayed with a predefined list

💵 Billing System
1. Generate bills with tax calculation
2. Store billing history
3. Print formatted receipts

📁 File-Based Storage
The system stores all info in text files:

users.txt – user accounts
appointments.txt – booked appointments
service_history.txt – assigned services
billing.txt – generated bills

🧱 File Structure
├── main.c
├── users.txt
├── appointments.txt
├── service_history.txt
├── billing.txt
├── parts_used.txt
├── service_list.txt
└── README.md

▶ How to Run
Compile the program:

gcc main.c -o car_service
Run the executable:

./car_service
Default admin credentials:

Username: admin
Password: 5410

👥 User Roles
Admin
1. Manage users
2. Manage appointments
3. Assign/edit/delete services
4. View billing & generate receipts
Salesperson
1. View appointments
2. Assign/edit/delete services
3. Generate bills
Customer
1. Book appointments
2. View own appointments

🧮 Service Pricing
Predefined services include:

Oil Change — $50
Car Wash — $30
General Service — $120
Interior Clean — $40
Engine Service — $200
Tax: 10% added to all services.

📝 Notes
The program uses simple file‑based storage (no database).
Compatible with Windows/macOS/Linux.
Uses cls/clear to clean terminal screen.

🤝 Contributing
Feel free to fork this repo, create issues, and submit pull requests!

📜 License
This project is open‑source under the MIT License.

⭐ If you found this useful, give the repo a star!
