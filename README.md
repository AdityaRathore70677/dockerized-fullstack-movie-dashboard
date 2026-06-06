Dockerized Full-Stack Movie Dashboard

A containerized full-stack web application built using React, Node.js, Express.js, MongoDB, and Docker. The application allows users to manage a movie collection through a modern dashboard interface while demonstrating containerization and multi-service deployment.

Features

* Add and delete movies
* Responsive dashboard UI
* React frontend
* Node.js & Express backend
* MongoDB database
* Dockerized services
* Docker Compose orchestration
* REST API integration

Tech Stack

Frontend

* React.js
* CSS

Backend

* Node.js
* Express.js

Database

* MongoDB

DevOps

* Docker
* Docker Compose

Project Architecture

Frontend (React)
↓
Backend API (Node.js + Express)
↓
MongoDB Database

All services run inside separate Docker containers and communicate through Docker Compose networking.

Installation

Clone Repository
git clone https://github.com/AdityaRathore70677/dockerized-fullstack-movie-dashboard.git
cd dockerized-fullstack-movie-dashboard

docker-compose up -d --build


Access Application

Frontend:
http://localhost:3000

Backend:
http://localhost:3001

MongoDB:
localhost:27017
