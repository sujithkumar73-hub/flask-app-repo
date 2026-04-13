# Modern Flask Application

A complete, elegantly designed Flask web application demonstrating basic routing and high-quality UI aesthetics.

## Features
- **Home Page**: A welcoming landing page.
- **Login Page**: Clean and modern authentication screen.
- **Register Page**: Seamless user onboarding form.
- **Responsive Design**: Premium dark-mode UI with sleek form elements and micro-animations.

## Project Structure
```text
myapp/
│
├── app.py               # Main Flask application file
├── requirements.txt     # Python dependencies
├── Dockerfile           # Docker configuration
├── static/
│   └── style.css        # Premium dark mode CSS
├── templates/
│   ├── home.html        # Home page template
│   ├── register.html    # Registration page template
│   └── login.html       # Login page template
└── README.md            # Project documentation
```

## Running Locally

1. Create a virtual environment and activate it:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
   ```
2. Install the requirements:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the Flask development server:
   ```bash
   python app.py
   ```
   *Note: Application will start on `http://0.0.0.0:80/`. You may need elevated privileges (sudo/Administrator) to bind to port 80. If it fails, change the port in `app.py` to `5000`.*

## Running using Docker

1. Build the Docker image:
   ```bash
   docker build -t myapp .
   ```
2. Run the Docker container:
   ```bash
   docker run -d -p 5000:80 myapp
   ```
   *You can then access the app at `http://localhost:5000`.*
