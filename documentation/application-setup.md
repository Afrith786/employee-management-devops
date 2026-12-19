# Employee Management Portal - Application Setup

## 1. Technology Stack

- Frontend: HTML, CSS, Bootstrap 5
- Backend: Python 3.9.25
- Framework: Flask
- Environment: Amazon Linux 2023 on AWS EC2

## 2. Project Structure

- app.py: Flask application entry point
- templates/index.html: Application home page
- static/css/: CSS files
- static/js/: JavaScript files

## 3. Flask Application

The Flask application:
- Initializes the Flask server.
- Defines the home route (/).
- Renders templates/index.html.
- Listens on port 5000.

## 4. Start Application

    source venv/bin/activate
    python app.py

## 5. Application Testing

Test command:

    curl http://localhost:5000

HTTP status verification:

    curl -s -o /dev/null -w "HTTP Status: %{http_code}\n" http://localhost:5000

## 6. Test Result

- Flask server started successfully.
- Home page rendered successfully.
- HTTP response: 200 OK.
- Local testing completed successfully.

## 7. Development Note

Flask development server is used for initial testing only.
A production WSGI server will be configured before deployment.
