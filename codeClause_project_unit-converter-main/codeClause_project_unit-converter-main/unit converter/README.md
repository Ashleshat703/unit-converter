# Unit Converter

A simple and beginner-friendly **Unit Converter** web project built with **HTML, CSS, and JavaScript**. This application converts values between **feet** and **inches** in real time using two-way input handling.

## Features

- Convert **feet to inches** instantly
- Convert **inches to feet** instantly
- Real-time conversion using JavaScript event listeners
- Clean and simple user interface
- Lightweight project with no external dependencies

## Tech Stack

- HTML5
- CSS3
- JavaScript

## Project Structure

```text
unit converter/
|-- unit.html
|-- unit.css
|-- unit.js
```

## How It Works

- When the user enters a value in the **feet** field, the app multiplies it by `12` and updates the **inches** field.
- When the user enters a value in the **inches** field, the app divides it by `12` and updates the **feet** field.
- Decimal values are rounded to 2 places when needed.

## Getting Started

1. Download or clone this repository.
2. Open the project folder.
3. Run `unit.html` in any modern web browser.

## Example Conversion

- `1 feet = 12 inches`
- `24 inches = 2 feet`

## Future Improvements

- Add more unit categories such as length, weight, and temperature
- Improve responsiveness for mobile devices
- Add input validation for invalid or empty values
- Improve accessibility and visual design

## Author

Created as a basic frontend practice project for learning JavaScript DOM manipulation and unit conversion logic.
