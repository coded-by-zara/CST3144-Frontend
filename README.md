# SmartSteps – Frontend

## Project Overview

SmartSteps is an after-school lesson booking web application designed for students and parents to discover, search and book educational activities.

This project was developed as part of the CST3144 Full Stack Development coursework at Middlesex University.

## Technologies Used

- Vue.js 3
- HTML5
- CSS3
- JavaScript
- Font Awesome
- Fetch API
- Git and GitHub
- GitHub Pages

## Core Features

- Display lessons retrieved from MongoDB Atlas through a REST API.
- Sort lessons by subject, location, price and available spaces in ascending or descending order.
- Add and remove lessons from the shopping cart.
- Dynamically update available lesson spaces.
- Calculate the total booking cost.
- Validate customer names and phone numbers using JavaScript regular expressions.
- Submit orders and update lesson availability through REST API requests.
- Display order confirmation messages.

## Additional Features

- Server-side search across lesson attributes.
- Teacher-based lesson filtering.
- Backend enrolment API for calculating purchased lesson spaces.
- Responsive homepage, navigation and shopping cart.
- Loading indicators, error messages and empty search states.
- Conditional rendering of lesson images and fallback icons.

## Running the Application Locally

1. Clone this repository.
2. Open the project folder in Visual Studio Code.
3. Open `index.html` using the Live Server extension.
4. Ensure that an internet connection is available to access the deployed backend API and external libraries.

The frontend is configured to communicate with the backend hosted on Render.

## Deployment

**Live Website:**

https://coded-by-zara.github.io/CST3144-Frontend/

**Frontend Repository:**

https://github.com/coded-by-zara/CST3144-Frontend

**Backend Repository:**

https://github.com/coded-by-zara/CST3144-Backend

**Backend Lessons API:**

https://smartsteps-m01017841.onrender.com/lessons

## Design

The SmartSteps interface uses a sea green, cream and caramel colour palette to create a welcoming educational environment. Responsive CSS layouts support desktop and mobile devices.

## Known Limitations

- Customer authentication and account management are not implemented.
- Real payment processing is not included.
- Customer validation checks character types rather than verifying identities or telephone numbers.
- Shopping cart contents are not retained after refreshing the page.
- Order creation and lesson availability updates are separate API operations.

## Future Improvements

- Customer registration and authentication.
- Persistent shopping carts.
- Enhanced customer information validation.
- Secure payment integration.
- Customer booking history.
- Improved transaction handling for concurrent bookings.

## Academic Project

Developed for CST3144 Full Stack Development, BSc Computer Science, Middlesex University.

Academic Year: 2026–2027.