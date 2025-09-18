SevaNest
Overview

SevaNest is a local service booking platform that connects users with trusted service providers such as plumbers, electricians, and tutors. It aims to make finding and booking local services easy, safe, and reliable.

Features

Search and explore services by category

View provider profiles, ratings, experience, and hourly rates

Book services and send messages to providers

Secure login and signup

Role-based access (User, Provider, Admin)

Tech Stack

Frontend: React / HTML / CSS / JavaScript
Backend: Node.js + Express
Database: MongoDB
Authentication: JWT

Setup Instructions

Clone the repository

git clone https://github.com/your-username/sevanest.git


Install backend dependencies

cd sevanest/sevanest-backend
npm install


Configure environment variables
Copy .env.example to .env and add your values

PORT=5000
MONGO_URI=your_database_url
JWT_SECRET=your_secret


Start the backend server

npm start


(Optional) Setup and run frontend

cd sevanest/sevanest-frontend
npm install
npm start

Folder Structure
sevanest/
 ├── sevanest-backend/   Backend code (Node.js + Express)
 ├── sevanest-frontend/  Frontend code (React or HTML)
 └── README.md

Screenshots

(Add homepage, provider list, and booking page screenshots here)

Contributing

Fork this repository

Create a feature branch

Commit your changes

Open a pull request

License

This project is licensed under the MIT License.
