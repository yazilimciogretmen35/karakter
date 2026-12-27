# Character Counter

A simple and interactive character counter application built with HTML, CSS, and JavaScript.

The application allows users to type a message into a text area while dynamically tracking the total number of characters entered and the remaining character limit.

## Project Overview

The Character Counter provides real-time feedback as users type their messages.

The maximum character limit is set to 50 characters. The application automatically updates both the total character count and the remaining character count based on user input.

## Features

- Real-time character counting.
- Maximum character limit of 50 characters.
- Dynamic remaining character calculation.
- Automatic counter initialization when the page loads.
- Clean and user-friendly interface.
- Custom CSS styling and layout.

## Technologies Used

- **HTML5:** Page structure and text area implementation.
- **CSS3:** Styling, positioning, and visual design.
- **JavaScript (ES6):** Character counting and dynamic content updates.
- **DOM Manipulation:** Selecting and updating HTML elements.
- **Event Handling:** Tracking user keyboard input.

## How It Works

1. The user enters text into the message area.
2. JavaScript listens for keyboard input events.
3. The application calculates the total number of characters using the `length` property.
4. The remaining character count is calculated by subtracting the entered character count from the maximum limit.
5. Both counters are updated dynamically on the page.

## Project Structure

```text
Character-Counter/
│
├── index.html
├── sty lim.css
├── scriptim.js
└── README.md
```

## Key JavaScript Concepts

- `querySelector()` – Selecting the text area element.
- `getElementById()` – Accessing HTML elements by their IDs.
- `addEventListener()` – Listening for user input events.
- `textContent` – Updating displayed character counts.
- `value.length` – Calculating the number of entered characters.
- `getAttribute()` – Retrieving the maximum character limit from HTML.

## Learning Outcomes

Through this project, I practiced:

- DOM element selection and manipulation.
- Handling keyboard events.
- Working with HTML attributes.
- Performing dynamic calculations.
- Updating the user interface based on user input.
- Separating HTML, CSS, and JavaScript code.

## Future Improvements

- Add a visual progress indicator.
- Change counter colors when approaching the character limit.
- Support configurable character limits.
- Improve mobile responsiveness.
- Use the `input` event for more comprehensive input detection.

## Author

**Metin Yüksel**

GitHub: [yazilimciogretmen35](https://github.com/yazilimciogretmen35)
