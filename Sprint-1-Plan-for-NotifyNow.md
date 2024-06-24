# Sprint 1 Plan for NotifyNow

### Duration: 2 Weeks Start date : 2024-06-20 to End date 2024-07-04

## Goals:
- Set up the initial project structure
- Implement user authentication and basic user management
- Develop the core functionality for creating, viewing, and managing reminders
- Set up the development environment, database, and necessary tools

## Task Breakdown:

### Primary Tasks:

**Bhumika & Samruddhi :**
- Complete the html/css tutorials.

### 1. Project Setup and Configuration

**Bhumika :**
- **Task:** Set up the Django project and configure MySQL database
install MySQL workbench software on dev VM. 

  - Create the Django project structure
<pavan>  
  - Configure the MySQL database in `settings.py`
  - Apply initial migrations and create a superuser
  - Commit the initial setup to the repository

**Samruddhi :**
- **Task:** Set up Celery and Redis for background task management
  - Install and configure Celery and Redis
  - Integrate Celery with Django
  - Set up a basic task to ensure Celery and Redis are working correctly
  - Document the setup process

### 2. User Authentication and Management

**Atharv :**
- **Task:** Implement user authentication
  - Create a custom user model if necessary
  - Set up user registration, login, and logout views
  - Create templates for registration, login, and logout
  - Integrate Django's built-in authentication system
  - Test the authentication flow

**Omkar :**
- **Task:** User management and profile
  - Create user profile model and views
  - Set up a profile page for users to view and edit their information
  - Implement forms for updating user profiles
  - Ensure profile data is properly saved and displayed

### 3. Reminder Functionality

**Atharv :**
- **Task:** Develop models and forms for reminders
  - Create the `Reminder` model with fields: `user`, `message`, `schedule_date`, `delivery_method`, and `status`
  - Develop forms for creating and updating reminders
  - Write unit tests for the `Reminder` model

**Bhumika :**
- **Task:** Create views for reminders
  - Develop views for creating, viewing, updating, and deleting reminders
  - Implement the logic for handling form submissions and saving reminders to the database
  - Write tests for the reminder views

**Omkar :**
- **Task:** Develop reminder templates
  - Create templates for creating and viewing reminders
  - Ensure templates are user-friendly and styled appropriately
  - Integrate templates with views to display reminder data

**Samruddhi :**
- **Task:** Implement list and detail views for reminders
  - Create a view to list all reminders for the logged-in user
  - Develop a detail view for individual reminders
  - Ensure proper navigation between list and detail views
  - Write tests for the list and detail views

## Sprint 1 Deliverables:
- Django project set up with MySQL configuration
- Celery and Redis integrated and functional
- User authentication (registration, login, logout) implemented
- User profile management implemented
- Basic reminder functionality (create, view, update, delete) implemented
- Templates for authentication and reminder functionality
- Unit tests for models and views

## Sprint Review:
- Conduct a sprint review meeting to demonstrate the completed functionality
- Collect feedback and document any issues or improvements for the next sprint
- Ensure all code is reviewed and mer
