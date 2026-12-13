# DigiStore Backend API

The backend service powering DigiStore, a digital marketplace mobile application. It provides the API infrastructure for application functionality, authentication, digital product operations, payments, and AI-powered services.

## Overview

Built with Django and Django REST Framework, the DigiStore backend provides a RESTful API consumed by the React Native mobile application.

The system integrates PostgreSQL for data management, JWT-based authentication, Stripe for payment processing, and Groq for AI-powered functionality.

## Key Features

- RESTful API built with Django REST Framework.
- JWT-based authentication.
- Digital marketplace backend functionality.
- PostgreSQL database integration.
- Stripe payment integration.
- AI service integration using Groq.
- API support for mobile application functionality.

## Technology Stack

- **Language:** Python
- **Backend Framework:** Django 5
- **API Framework:** Django REST Framework
- **Database:** PostgreSQL
- **Authentication:** JWT
- **Payment Integration:** Stripe
- **AI Integration:** Groq

## Installation

### 1. Clone the repository

```bash
git clone YOUR_BACKEND_REPOSITORY_URL
cd YOUR_BACKEND_PROJECT_FOLDER
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

On macOS/Linux:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file and configure the environment variables required by the project, including database credentials and the relevant service API keys.

Keep all secrets private. Never upload your `.env` file or expose API credentials in the repository.

### 5. Apply database migrations

```bash
python manage.py migrate
```

### 6. Start the development server

```bash
python manage.py runserver
```

The API will be available locally at:

http://127.0.0.1:8000/

## Related Application

DigiStore Mobile Application:

Android APK: https://github.com/ADEBOTE-DANIEL/DIGISTORE/releases/download/v1.0.0/DigiStore-v1.0.0.apk

## Developer

**Daniel Adebote**

- GitHub: https://github.com/ADEBOTE-DANIEL
- LinkedIn: https://www.linkedin.com/in/daniel-adebote-4683093b2
- Email: dannyadebote16@gmail.com

---

DigiStore — Backend API.
