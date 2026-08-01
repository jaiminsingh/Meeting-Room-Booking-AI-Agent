# Meeting Room Booking AI Agent

## Overview

Meeting Room Booking AI Agent is an AI-powered assistant that simplifies
booking meeting rooms through natural language conversations. Users can
check room availability, book, update, or cancel reservations without
navigating complex interfaces.

## Preview

![Application Preview](docs/chatbot.jpg)

## System Architecture

![Architecture](docs/system_architecture.svg)

## Workflow

``` text
User
  │
  ▼
AI Assistant
  │
  ├── Understands request
  ├── Checks room availability
  ├── Creates / Updates / Cancels booking
  └── Returns confirmation
  ▼
Meeting Room Database
```

## Features

-   Natural language room booking
-   Check room availability
-   Create, modify, and cancel bookings
-   AI-powered conversation flow
-   Clean and modular architecture

## Tech Stack

-   Python
-   AI Agent Framework
-   REST APIs
-   SQLite / Database
-   HTML, CSS, JavaScript

## Project Structure

``` text
.
├── app/
├── docs/
├── static/
├── templates/
├── requirements.txt
└── README.md
```

## Installation

``` bash
git clone <repository-url>
cd Meeting-Room-Booking-AI-Agent
pip install -r requirements.txt
python app.py
```

## How It Works

1.  User submits a booking request.
2.  The AI extracts meeting details.
3.  Room availability is verified.
4.  Reservation is created or updated.
5.  Confirmation is returned.

## Future Improvements

-   Calendar integration
-   Email notifications
-   Multi-location support
-   Admin dashboard

## License

This project is intended for learning and demonstration purposes.
