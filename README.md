# Library Management System

A Ruby on Rails study project that simulates a library management system. This project was created for learning purposes to explore Rails concepts, best practices, and web development patterns.

## About the Project

This application represents a digital library where users can:

- Browse and search for books
- Manage book inventory
- Handle user registrations and authentication
- Track book loans and returns
- Generate reports and statistics

## Technologies Used

- **Ruby on Rails** - Web application framework
- **SQLite** - Database (development environment)
- **Stimulus** - JavaScript framework for Rails
- **Turbo** - SPA-like page acceleration
- **Bootstrap** - CSS framework (if applicable)

## Prerequisites

Before running this application, make sure you have:

- Ruby (version specified in `.ruby-version` or `Gemfile`)
- Rails gem
- SQLite3
- Node.js and npm/yarn

## Setup Instructions

1. **Install dependencies**

   ```bash
   bundle install
   npm install
   ```

2. **Database setup**

   ```bash
   rails db:create
   rails db:migrate
   rails db:seed
   ```

3. **Start the server**

   ```bash
   rails server
   ```

4. **Visit the application**

   Open your browser and go to `http://localhost:3000`
