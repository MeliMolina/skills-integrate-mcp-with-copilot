# Mergington High School Activities API

A simple FastAPI application for viewing extracurricular activities and managing student registrations.

## Features

- Publicly view activities and participants
- Allow teachers to sign up and unregister students

## Getting Started

1. Install the dependencies:

   ```
   pip install fastapi uvicorn
   ```

2. Configure teacher credentials in the environment. Do not commit credentials to the repository:

   ```sh
   export TEACHER_USERNAME=teacher
   export TEACHER_PASSWORD='choose-a-strong-password'
   ```

3. Run the application:

   ```
   python app.py
   ```

4. Open your browser and go to:
   - API documentation: http://localhost:8000/docs
   - Alternative documentation: http://localhost:8000/redoc

## API Endpoints

| Method | Endpoint                                                             | Description                                                         |
| ------ | -------------------------------------------------------------------- | ------------------------------------------------------------------- |
| GET    | `/activities`                                                        | Get all activities with their details and current participant count |
| POST   | `/auth/login`                                                        | Verify teacher credentials using HTTP Basic authentication          |
| POST   | `/activities/{activity_name}/signup?email=student@mergington.edu`    | Teacher-only student signup                                         |
| DELETE | `/activities/{activity_name}/unregister?email=student@mergington.edu` | Teacher-only student unregistration                                 |

The login UI keeps teacher credentials in page memory only and sends them via HTTP Basic authentication. A page refresh logs the teacher out. Use HTTPS when exposing the application beyond a trusted local development environment.

## Data Model

The application uses a simple data model with meaningful identifiers:

1. **Activities** - Uses activity name as identifier:

   - Description
   - Schedule
   - Maximum number of participants allowed
   - List of student emails who are signed up

2. **Students** - Uses email as identifier:
   - Name
   - Grade level

All data is stored in memory, which means data will be reset when the server restarts.
