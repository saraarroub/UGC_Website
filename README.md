# UGC Agency Website

A French-language website for a UGC (User-Generated Content) agency, developed during a one-month student internship.

The website presents the agency's services, showcases video content and case studies, and includes a contact form.

## Features

- Agency and service presentation
- UGC video gallery with interactive playback
- Client testimonials and case studies
- Contact form connected to MySQL and Web3Forms
- Responsive layout

## Technologies

PHP · MySQL · HTML · CSS · JavaScript

## Project structure

~~~text
├── index.php          Main website page
├── assets/
│   ├── css/           Stylesheets
│   ├── images/        Images
│   └── videos/        Video content
├── config/            Configuration examples
└── database/          SQL schema
~~~

## Run locally

1. Place the project in the WampServer www directory.
2. Copy the two example files in config/ to database.php and local.php respectively. Enter your MySQL credentials and Web3Forms access key.
3. Start WampServer and import database/schema.sql through phpMyAdmin.
4. Open http://localhost/UGC_Website/ (or use your folder name).

Local configuration files are excluded from Git.