# Registration Form with Real-Time Validation

## Overview
This project is a simple and responsive Registration Form built using HTML, Tailwind CSS, and JavaScript. The form performs real-time validation on user inputs and ensures that all fields meet the required criteria before enabling the submit button.

## Features

- Real-time form validation
- Responsive UI using Tailwind CSS
- Name field validation (cannot be empty)
- Email format validation using Regular Expression (Regex)
- Password validation with a minimum length of 6 characters
- Error messages displayed instantly
- Submit button remains disabled until all fields are valid
- Success message displayed upon successful registration

## Technologies Used

- HTML5
- Tailwind CSS
- JavaScript (ES6)

## Validation Rules

### Name
- Must not be empty

### Email
- Must be in a valid email format
- Example: `user@example.com`

### Password
- Must contain at least 6 characters

## Project Structure

```text
registration-form/
│
├── index.html
└── README.md
