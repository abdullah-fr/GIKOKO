
This project is a Flask based community platform where users can create accounts, manage profiles, publish posts in different categories, and communicate with other users through direct messages.

It focuses on backend logic, database integration, and secure authentication using modern password hashing.

## Features

User registration and login system  
Secure password hashing using Argon2  
User profile creation and editing  
Profile picture upload  
Create, edit, and delete posts  
Posts organized by categories  
View all posts or personal posts  
Direct messaging between users  
User search functionality  
Session based authentication  

## Tech Stack

Python  
Flask  
PostgreSQL  
Psycopg2  
Argon2  
HTML CSS JavaScript  

## Project Structure

Flask routes handle authentication, posts, profiles, and messaging  
PostgreSQL is used for persistent data storage  
Jinja templates are used for rendering pages  
Static folder stores profile images and assets  

## Database Overview

Users table stores account and profile information  
Posts table stores user posts with categories and timestamps  
Messages table handles direct user communication  

## Setup Instructions

1. Clone the repository
2. Create a PostgreSQL database
3. Update database credentials in the Flask file
4. Install required Python packages
5. Run the Flask application

## Run the Application

Make sure PostgreSQL is running, then start the server using

python app.py

The app will run locally in debug mode.

## Notes

This project was built for learning purposes and demonstrates full CRUD operations, authentication flow, and database driven web development using Flask.

## Future Improvements

Better input validation  
Environment variables for secrets  
Improved UI and responsiveness  
Pagination for posts  
Websocket based real time messaging  

## team members
Abdullah Shabbir
Syed Faiq Haider Naqvi
Hassan Ahmed
Usama Sadiq
