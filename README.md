# PHP and MySQL Starter Model

A small object-oriented PHP starter with reusable login and database code.

## Features

- `Config` for the MySQLi connection
- `Crud` for common queries
- `Auth` for login and roles
- `Lib` for helpers such as encryption, dates and money
- Admin and user dashboards

## Built with

- PHP
- MySQL (MySQLi)
- OpenSSL

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP and MySQL server.
2. Clone the repository into your web root (`htdocs` in XAMPP):

   ```bash
   git clone https://github.com/code-preacher/mymodel_php_mysql.git
   ```
3. Create a MySQL database named `mymodel` and import `sql/mymodel.sql` (for example in phpMyAdmin).
4. Set your database host, user and password in `classes/db/db.php`.
5. Start Apache and MySQL, then open `http://localhost/mymodel_php_mysql/`.

## Database tables

`login`

## Project structure

| Folder | Contents |
| --- | --- |
| `admin/` | Admin pages |
| `api/` | API file |
| `classes/` | Database, CRUD and login classes |
| `config/` | Startup file |
| `library/` | Helper functions |
| `sql/` | Database file |
| `user/` | User pages |

## Notes

- Queries are built from strings, so add prepared statements before using this in production.
