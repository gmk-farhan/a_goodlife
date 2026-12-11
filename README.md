# A Good Life — Film Website
A responsive, full-stack promotional website for the film A Good Life, built with Python, Flask, Flask-SQLAlchemy, HTML, CSS, JavaScript, and MySQL support.

The site introduces the film, shares its story and trailer, presents behind-the-scenes photography and team information, and provides contact, registration, and electronic press kit (EPK) email-capture features.

## Features

- Responsive navigation with a mobile hamburger menu
- Home page with cinematic hero-video area, film introduction, image galleries, quick links, and promotional 108 Wren Street section.
- Story page with synopsis, tone and narrative style, director statement, and film stills
- Trailer page with video player, credits, key facts, and events section
- EPK page with press-image gallery and email-form modal
- Behind-the-scenes page with image galleries
- Team page with profile cards, roles, bio, and contact links
- Contact page with enquiry form and FAQ section
- Registration page with server-side validation and password hashing
- SQLAlchemy database models for registrations, EPK requests, and contact messages

## Color palette
- Primary: `e6e6e6`
- Surface and navigation text: `#113344`
- Accent: `#1b88b0`
- Shadow: `#CCCCCC`

## Font type
Arial, Helvetica, sans-serif.

## Tech Stack
Backend:
    Python (Flask)
    Flask-SQLAlchemy
Frontend:
    HTML
    CSS
    JavaScript
    jQuery
Database:
    MySQL
Run the Application by using this command
    python app.py
Open your browser and go to:
http://127.0.0.1:5000/

Hosted link: https://a-goodlife.onrender.com/

GitHub link: https://github.com/gmk-farhan/a_goodlife

## Sitemap
a_goodlife/
├── app.py
├── static/
│   ├── Images/
        |──BTS/
        |──Stills
    ├── jquery
    ├── Script
    ├── EPK.pdf
│   └── CSS files
└── templates/
    ├── base.html
    ├── index.html
    ├── Story.html
    ├── epk.html
    ├── trailer.html
    ├── bts.html
    └── filmmakers.html

## Key Modules
Registration - Handles user registration data
Epk_download - Stores user email to download epk pdf
Contact - Stores user messages

## Validation Rules
Name         | Minimum 3 alphabetic characters 
Email        | Valid email format
Password     | Starts with capital letter, min 8 characters
Confirm Pass | Must match password

# Farhan's – Project Responsibilities**

- Completed the design and development of the Story Page.
- Designed and developed the EPK (Electronic Press Kit) Page.
- Designed and developed the Trailer Page.
- Designed and developed the Behind-the-Scenes Page.
- Designed and developed the Team Page.
- Designed and managed the project database.
- Managed website hosting and deployment.
- Conducted testing, debugging, and performance checks.
- Handled overall project integration and implementation.
- Managed all remaining technical tasks to ensure the complete project was functional and ready for delivery.

# Joao's – Project Responsibilities
- Completed the Jinja template, including the header, footer, and hamburger menu.
- Designed and developed the Registration Page.
- Designed and developed the Index (Home) Page.
- Designed and developed the Contact Us Page.
- Ensured consistent design, layout, and navigation across all pages.

## Note
The database hosted on Render is currently not functioning as expected. Please configure and integrate the database locally using VS Code and XAMPP to ensure full application functionality and reliable data management.