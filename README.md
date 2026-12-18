# UGC Website

A French-language UGC agency website created as a one-month student internship project. It presents agency services, video examples, case studies and a contact form.

## Technologies

PHP, MySQL, HTML, CSS and JavaScript.

## Run locally with WampServer

1. Copy the project into `C:\wamp64\www\UGC_Website`.
2. Copy `config/database.example.php` to `config/database.php` and enter your local MySQL credentials.
3. Copy `config/local.example.php` to `config/local.php` and add your Web3Forms access key.
4. Start WampServer and import `database/schema.sql` using phpMyAdmin.
5. Open http://localhost/UGC_Website/.

Local configuration files are excluded from Git. The contact form uses MySQL and Web3Forms.

## Project structure

- `index.php` — main page
- `assets/` — styles, images and videos
- `config/` — local configuration and examples
- `database/` — SQL schema