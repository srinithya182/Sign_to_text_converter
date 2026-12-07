# Sign to Text Converter | Indian Sign Language Recognition

### Deep Learning-Based Sign Recognition and Web Application

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?logo=keras&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00)

## Overview

Sign to Text Converter is a deep learning-based web application
designed to recognize Indian Sign Language (ISL) gestures and
convert them into readable characters.

The application integrates a trained recognition model with a
Flask backend, image preprocessing pipeline, user authentication,
database management, and an interactive web interface.

The project explores how artificial intelligence and computer
vision can be used to develop assistive communication technologies
and improve digital accessibility.

## Table of Contents

- [Problem Statement](#problem-statement)
- [Project Objectives](#project-objectives)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [Recognition Model](#recognition-model)
- [Image Processing Pipeline](#image-processing-pipeline)
- [Database Design](#database-design)
- [Application Routes](#application-routes)
- [Repository Structure](#repository-structure)
- [Installation and Configuration](#installation-and-configuration)
- [Application Workflow](#application-workflow)
- [Engineering Considerations](#engineering-considerations)
- [Limitations](#limitations)
- [Future Enhancements](#future-enhancements)

## Problem Statement

Communication between sign language users and individuals
unfamiliar with sign language can present accessibility challenges.

Manual interpretation may not always be available, creating an
opportunity for computer vision and deep learning systems to
assist with gesture recognition.

This project investigates an automated approach to recognizing
Indian Sign Language alphabet and numeric gestures through a
web-based interface.

## Project Objectives

- Recognize supported Indian Sign Language gestures.
- Convert visual gesture inputs into readable characters.
- Integrate a trained deep learning model into a web application.
- Provide prediction confidence alongside recognition results.
- Implement user registration and authentication.
- Maintain user-specific prediction history.
- Explore AI-based solutions for accessible communication.

## Key Features

### Sign Language Recognition

- Deep learning-based gesture classification.
- Support for alphabet and numeric sign classes.
- Image-based prediction.
- Character recognition with confidence scores.
- Automated image preprocessing.

### User Management

- User registration and login.
- Password hashing using Werkzeug.
- Session-based authentication using Flask-Login.
- Protected dashboard and prediction routes.
- User-specific prediction history.

### Prediction Management

- Storage of recognized characters.
- Prediction confidence recording.
- Timestamp-based prediction history.
- Dashboard displaying recent predictions.
- JSON responses for frontend integration.

### Web Application

- Flask-based backend.
- Template-driven web interface.
- Image upload and validation.
- Database integration through SQLAlchemy.
- Environment-based application configuration.

## System Architecture

```mermaid
flowchart TD
    A[User] --> B[Web Interface]
    B --> C[Flask Backend]

    C --> D[Authentication]
    D --> E[User Database]

    C --> F[Image Upload]
    F --> G[File Validation]
    G --> H[Image Preprocessing]

    H --> I[Trained Recognition Model]
    I --> J[Class Prediction]
    J --> K[Character and Confidence]

    K --> L[JSON Response]
    K --> M[Prediction Database]

    L --> B
    M --> N[Dashboard and History]
    N --> B
```

The architecture separates user interaction, backend processing,
model inference, and persistent data management into logical
application components.

## Technology Stack

| Layer | Technologies |
|---|---|
| Programming Language | Python |
| Backend Framework | Flask |
| Deep Learning | TensorFlow, Keras |
| Model Approach | RNN-based classification |
| Image Processing | Pillow, NumPy |
| Computer Vision Dependency | OpenCV |
| Frontend | HTML, Flask Templates |
| Database ORM | Flask-SQLAlchemy |
| Authentication | Flask-Login |
| Password Hashing | Werkzeug |
| Configuration | Python-dotenv |
| API Communication | HTTP, JSON |
| Version Control | Git, GitHub |

## Recognition Model

The application integrates a previously trained Keras model
for classifying Indian Sign Language gestures.

### Supported Classes

The application defines 35 output class labels.

| Category | Classes | Count |
|---|---|---:|
| Alphabets | A-Z | 26 |
| Numbers | 1-9 | 9 |
| Total | Alphabet and numeric gestures | 35 |

### Model Configuration

| Parameter | Value |
|---|---|
| Model file | isl_rnn_model.keras |
| Image resolution | 64 x 64 |
| Color channels | 3 (RGB) |
| Input normalization | Pixel values scaled to 0-1 |
| Configured output classes | 35 |
| Prediction method | Maximum model output score |
| Output | Recognized character and confidence |

The application loads the saved model during initialization
and performs inference when a user submits an image.

## Image Processing Pipeline

The RGB image prediction endpoint follows this workflow:

```mermaid
flowchart TD
    A[Input Gesture Image] --> B[File Extension Validation]
    B --> C[Save Uploaded Image]
    C --> D[Convert Image to RGB]
    D --> E[Resize to 64 x 64]
    E --> F[Convert to NumPy Array]
    F --> G[Normalize Pixel Values]
    G --> H[Reshape Model Input]
    H --> I[Model Inference]
    I --> J[Select Highest Scoring Class]
    J --> K[Recognized Character]
    J --> L[Confidence Score]
    K --> M[Store Prediction]
    L --> M
    M --> N[Return Result]
```

### Preprocessing Steps

1. Receive the uploaded gesture image.
2. Validate the supported file extension.
3. Convert the image into RGB format.
4. Resize the image to 64 x 64 pixels.
5. Convert the image into a numerical array.
6. Normalize pixel values by dividing by 255.
7. Reshape the input to match the model requirements.
8. Perform model inference.
9. Map the highest scoring output to a class label.
10. Return the recognized character and confidence score.

### Model Input Shape

```text
(1, 64, 64, 3)

1  - Batch size
64 - Image height
64 - Image width
3  - RGB color channels
```

### Supported Image Formats

- PNG
- JPG
- JPEG
- GIF

## Database Design

The application uses Flask-SQLAlchemy to define relational
database models for user management and prediction storage.

### Database Models

| Model | Responsibility |
|---|---|
| User | Account details and hashed passwords |
| Prediction | Recognized characters and confidence scores |
| Translation | Schema for translation records |
| Favorite | Schema for bookmarked translations |
| SharedTranslation | Schema for translation sharing |
| UserSettings | Schema for user preferences |
| UsageStatistics | Schema for application usage tracking |

The User and Prediction models support the implemented
authentication, dashboard, and prediction history workflows.

The additional models provide a foundation for extending
translation management and personalization features.

### Entity Relationship Diagram

```mermaid
erDiagram
    USER ||--o{ PREDICTION : records
    USER ||--o{ TRANSLATION : creates
    USER ||--o{ FAVORITE : bookmarks
    USER ||--o| USER_SETTINGS : configures
    USER ||--o| USAGE_STATISTICS : tracks
    TRANSLATION ||--o{ FAVORITE : referenced_by
    TRANSLATION ||--o{ SHARED_TRANSLATION : shared_as

    USER {
        int id PK
        string username
        string email
        string password_hash
        datetime date_joined
    }

    PREDICTION {
        int id PK
        int user_id FK
        string filename
        string predicted_class
        float confidence
        datetime timestamp
    }

    TRANSLATION {
        int id PK
        int user_id FK
        string image_path
        string prediction
        float confidence
        string type
        datetime created_at
    }

    FAVORITE {
        int id PK
        int user_id FK
        int translation_id FK
        datetime created_at
    }

    SHARED_TRANSLATION {
        int id PK
        int translation_id FK
        int shared_by FK
        int shared_with FK
        boolean is_active
        datetime expires_at
    }

    USER_SETTINGS {
        int id PK
        int user_id FK
        string theme
        boolean notifications_enabled
    }

    USAGE_STATISTICS {
        int id PK
        int user_id FK
        int translations_count
        datetime last_translation_at
    }
```

## Application Routes

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Application landing page |
| GET | `/about` | Project information |
| GET, POST | `/signup` | User registration |
| GET, POST | `/login` | User authentication |
| GET | `/logout` | End authenticated session |
| GET | `/dashboard` | Recent user predictions |
| GET | `/history` | User prediction history |
| POST | `/predict` | Gesture image prediction |
| POST | `/predict_image` | RGB image prediction |

Prediction, dashboard, and history routes require
an authenticated user session.

### Example Prediction Response

The following is an illustrative response from the
`/predict_image` endpoint:

```json
{
    "prediction": "A",
    "confidence": 95.20,
    "image_url": "/static/uploads/sample.jpg"
}
```

The confidence value shown above is an example response,
not a measured model accuracy result.

## Repository Structure

```text
Sign_to_text_converter/
│
├── instance/
│   └── Local application instance data
│
├── models/
│   └── Recognition model artifacts
│
├── static/
│   └── Frontend assets and uploaded images
│
├── templates/
│   └── HTML application templates
│
├── utils/
│   └── Supporting utilities
│
├── app.py
├── config.py
├── pro.env
├── requirements.txt
└── README.md
```

### Core Components

| Component | Responsibility |
|---|---|
| `app.py` | Flask initialization, authentication, database models, routes, and inference |
| `config.py` | Application configuration file |
| `models/` | Model artifacts |
| `templates/` | Web application templates |
| `static/` | Static frontend resources |
| `utils/` | Supporting utilities |
| `instance/` | Local application instance data |
| `requirements.txt` | Python dependency definitions |
| `pro.env` | Environment configuration |

## Installation and Configuration

### Prerequisites

- Python
- Git
- Compatible TensorFlow and Keras versions
- Python virtual environment
- Trained recognition model

### 1. Clone the Repository

```bash
git clone https://github.com/srinithya182/Sign_to_text_converter.git

cd Sign_to_text_converter
```

### 2. Create a Virtual Environment

#### macOS / Linux

```bash
python3 -m venv .venv

source .venv/bin/activate
```

#### Windows

```powershell
python -m venv .venv

.\.venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

TensorFlow and Keras must also be installed using versions
compatible with the saved recognition model.

The original dependency file represents the development
environment and may require compatibility adjustments.

### 4. Configure Environment Variables

Create or configure a local `pro.env` file.

Example configuration:

```env
SECRET_KEY=replace-with-a-random-secret
SQLALCHEMY_DATABASE_URI=sqlite:///sign_language.db
UPLOAD_FOLDER=static/uploads
```

Never publish real secret keys or private database credentials.

### 5. Configure the Model Path

The original implementation contains a machine-specific
model path in `app.py`.

Update it to reference the model file within your local
repository before starting the application.

### 6. Start the Application

```bash
python app.py
```

Once the dependencies and model are configured correctly,
the Flask development server can be accessed at:

```text
http://127.0.0.1:5000
```

The setup instructions describe the intended development
workflow. Compatibility with newer environments has not
been independently verified.

## Application Workflow

1. Open the application in a web browser.
2. Create a user account.
3. Log in using registered credentials.
4. Access the user dashboard.
5. Submit a supported sign gesture image.
6. Allow the backend to preprocess the image.
7. Generate a prediction using the trained model.
8. Display the recognized character and confidence score.
9. Store the prediction in the database.
10. Access previous results through the history page.

## Engineering Considerations

The project explores several software engineering concepts:

- Integration of machine learning models into web applications.
- Backend API design and JSON communication.
- User authentication and session management.
- Password hashing and credential handling.
- Relational database modelling.
- Image upload validation and preprocessing.
- Persistent user-specific prediction records.
- Separation of frontend templates and backend logic.
- Environment-based application configuration.
- Model serialization and inference integration.

## Limitations

- Recognition is restricted to the configured gesture classes.
- Prediction quality depends on image quality, lighting,
  background conditions, and model generalization.
- Character classification does not constitute complete
  Indian Sign Language sentence translation.
- Continuous video and webcam recognition require further
  verification against the available implementation.
- The original training dataset and complete evaluation
  results are not documented in this repository.
- Dependency and model compatibility may vary across environments.
- The application is an experimental prototype rather than
  a production-ready accessibility platform.

## Future Enhancements

- Expand recognition to additional ISL gestures and words.
- Improve continuous video and webcam-based recognition.
- Introduce temporal gesture sequence recognition.
- Explore sentence-level sign language interpretation.
- Add text-to-speech functionality.
- Improve recognition under varied lighting and backgrounds.
- Introduce automated unit and integration tests.
- Improve model evaluation and reproducibility.
- Implement translation favorites and sharing workflows.
- Strengthen upload validation and application security.
- Containerize the application using Docker.
- Deploy the application through a cloud platform.

## Project Purpose

This project demonstrates the integration of artificial
intelligence, computer vision, backend development, and
database management to explore assistive communication
technologies.

It is intended for educational and experimental purposes.

---

Developed by Nithya
