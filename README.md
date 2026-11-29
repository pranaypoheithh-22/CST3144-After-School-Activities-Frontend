
# LearnHub - After-School Activities

## CST3144 Full Stack Web Development Coursework

LearnHub is an after-school activities booking website developed using Vue.js, Express.js and MongoDB Atlas.

The website allows students and parents to browse activities, search for lessons, view teacher information and book available spaces.

## Live Website

https://pranaypoheithh-22.github.io/CST3144-After-School-Activities-Frontend/

## Backend API

https://cst3144-after-school-activities-backend.onrender.com

## Technologies Used

- HTML5
- CSS3
- JavaScript
- Vue.js 3
- Font Awesome
- Express.js
- Node.js
- MongoDB Atlas
- Git and GitHub
- GitHub Pages
- Render

## Website Features

### Lesson Listings

The website displays 10 after-school activities:

1. Art
2. Mathematics
3. Science
4. Music
5. Football
6. Computer Science
7. English
8. Photography
9. Geography
10. Dance

Each lesson displays:

- Lesson image
- Subject
- Teacher name
- Location
- Price in Mauritian rupees
- Available spaces
- Add to Cart button

### Search

Users can search for lessons by:

- Subject
- Location
- Teacher name

### Sorting

Lessons can be sorted by:

- Subject
- Teacher
- Location
- Price
- Available spaces

Both ascending and descending sorting are supported.

### Shopping Cart

Users can:

- Add lessons to the cart
- Remove lessons from the cart
- View selected lessons
- View the total booking price

### Checkout

The checkout form collects:

- Customer name
- Phone number

The form validates user information before submitting a booking.

### Booking Confirmation

Successful bookings display a confirmation message, booking ID and total price.

### Lesson Availability

Available spaces are retrieved from MongoDB through the backend API.

The backend checks availability and prevents bookings when insufficient spaces remain.

### Lesson Images

Each lesson has a realistic image served by the Express backend.

## Frontend and Backend Communication

The Vue.js frontend communicates with the Express.js backend using the JavaScript Fetch API.

GET /lessons retrieves available activities.

POST /orders submits bookings.

The backend connects to MongoDB Atlas to retrieve and update data.

## Project Structure

- index.html - Website structure and Vue.js application
- style.css - Website styling
- README.md - Frontend documentation

## Running the Frontend Locally

1. Download or clone the frontend repository.
2. Open the project folder in Visual Studio Code.
3. Open index.html using a local development server, such as VS Code Live Server.
4. Ensure an internet connection is available for the Vue.js CDN and deployed backend.

The frontend uses Vue.js through a CDN, so no frontend npm installation is required.

## Deployment

The frontend is deployed using GitHub Pages.

The backend is deployed separately using Render.

MongoDB Atlas is used for database storage.

## Design

LearnHub uses:

- Black backgrounds
- White text
- Orange accent colours
- Responsive lesson cards
- Realistic lesson images

## Security

Administrator-only lesson updates are protected by an API key on the backend.

Database credentials and administrator API keys must not be included in the frontend source code.

## Coursework

Module: CST3144

Project: After-School Activities

Application Name: LearnHub
