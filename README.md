<img width="1123" height="280" alt="Screenshot 2026-12-15 135542" src="https://github.com/user-attachments/assets/1c52f4c6-c330-4f0c-b5c3-45166c7223fc" />
<img width="1096" height="472" alt="Screenshot 2026-12-15 135522" src="https://github.com/user-attachments/assets/225b62b8-d7c5-4ef5-bc5d-e677c7fcff81" />
<img width="1110" height="582" alt="Screenshot 2026-12-15 134322" src="https://github.com/user-attachments/assets/7a52eef4-ecdf-4bfc-a760-78b1f3769861" />
<img width="1100" height="631" alt="Screenshot 2026-12-15 135505" src="https://github.com/user-attachments/assets/db66ecaa-f4c1-4be9-9f88-74db5b3819e8" />
<img width="1096" height="647" alt="Screenshot 2026-12-15 134237" src="https://github.com/user-attachments/assets/8db42b7a-e611-4da7-b8ca-1213da380e3e" />
<img width="1020" height="672" alt="Screenshot 2026-12-15 132852" src="https://github.com/user-attachments/assets/085e06d6-4a03-43e2-8c7a-4b6b4b888dec" />
<img width="1215" height="592" alt="Screenshot 2026-12-15 132834" src="https://github.com/user-attachments/assets/5289d0b9-6093-4189-86da-30a96ff1de20" />
# Real Estate Property Portal

A PHP + MySQL + Bootstrap 5 web application where registered users can list and manage real estate properties.

## Features

- User registration and login (`password_hash` / `password_verify`, PHP sessions)
- Dashboard with responsive Bootstrap property cards
- Add, edit and delete properties with image upload
- Manage properties table view
- User management (edit / delete users)
- Bootstrap UI components page
- Excel (.xlsx) and PDF download buttons
- Session-protected pages, CSRF protection, prepared statements

## Tech Stack

HTML, CSS, Bootstrap 5, PHP, MySQL

## Requirements

- PHP 7.4+ with `mysqli`, `mbstring`, `fileinfo` and `zip` extensions
- MySQL / MariaDB
- XAMPP, WAMP or Laragon

## Installation

1. Copy the project folder to your web root (e.g. `C:\xampp\htdocs\real-estate-portal`).
2. Start Apache and MySQL.
3. Import `database.sql` using phpMyAdmin.
4. Update the database credentials in `db.php` if needed.
5. Make sure the `uploads/` folder is writable.
6. Open `http://localhost/real-estate-portal/` in your browser.

## Project Structure

| File | Description |
|------|-------------|
| `db.php` | Database connection |
| `header.php` / `footer.php` | Common layout |
| `register.php` / `login.php` / `logout.php` | Authentication |
| `dashboard.php` | Property cards |
| `add_property.php` | Add property |
| `manage_properties.php` | Properties table |
| `edit_property.php` / `delete_property.php` | Update / delete property |
| `user_management.php` | Users table |
| `edit_user.php` / `delete_user.php` | Update / delete user |
| `ui_components.php` | Accordion and sample UI |
| `export_excel.php` / `export_pdf.php` | Downloads |
| `database.sql` | Database export |

## Database Tables

- `users` (id, full_name, email, password)
- `properties` (id, user_id, property_name, location, price, property_type, image, created_at)
