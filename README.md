# LearnHub — Frontend

## CST3144 Full Stack Development Coursework

LearnHub is an after-school activities booking website developed using Vue.js, HTML, CSS and JavaScript.

The application allows students and parents to browse available lessons, search and sort activities, add lessons to a shopping cart and complete bookings.

This repository contains the frontend application.

## Live Application

**Frontend GitHub Repository:**

https://github.com/pranaypoheithh-22/CST3144-After-School-Activities-Frontend

**Live Website (GitHub Pages):**

https://pranaypoheithh-22.github.io/CST3144-After-School-Activities-Frontend/

**Backend API (Render):**

https://cst3144-after-school-activities-backend.onrender.com/lessons

## Technologies Used

- HTML5
- CSS3
- JavaScript
- Vue.js 3
- Font Awesome
- Fetch API
- Git and GitHub
- GitHub Pages

Vue.js is loaded using a CDN.

The frontend communicates with the Express.js backend using JavaScript `fetch()`.

## Frontend Features

### 1. Display Lessons

The website displays 10 after-school lessons and activities.

Each lesson includes:

- Subject
- Teacher name
- Location
- Price
- Available spaces
- Lesson image
- Add to Cart button

Lessons are retrieved from MongoDB Atlas through the Express.js backend.

Vue.js `v-for` is used to display the lessons dynamically.

### 2. Search Functionality

Users can search for lessons using the search bar.

The current frontend search supports:

- Subject names
- Locations
- Teacher names

The search functionality uses Vue.js to filter the retrieved lesson data.

### 3. Sorting Functionality

Users can sort lessons by:

- Subject
- Teacher
- Location
- Price
- Available spaces

Each sorting option supports:

- Ascending order
- Descending order

Sorting is implemented using JavaScript and Vue.js computed properties.

### 4. Add to Cart

Each lesson has an Add to Cart button.

When a user clicks Add to Cart:

1. The selected lesson is added to the shopping cart.
2. The cart quantity increases.
3. The displayed available spaces decrease by one.

The Add to Cart button is disabled when no spaces remain.

The button remains visible even when a lesson is fully booked.

### 5. Shopping Cart

The shopping cart displays the lessons selected by the customer.

Users can:

- Open the shopping cart.
- View selected lessons.
- View lesson information and prices.
- Remove lessons from the cart.
- Return to the lesson listing page.

Removing a lesson restores its displayed availability.

The Shopping Cart button is disabled when the cart is empty.

### 6. Checkout Validation

Customers must enter:

- Full name
- Phone number

The form validates customer information using JavaScript.

**Name validation:**
- Accepts letters and spaces.
- Rejects numbers and special characters.
- Cannot be empty.

**Phone validation:**
- Accepts digits only.
- Rejects letters and special characters.
- Cannot be empty.

The Confirm Booking button remains visible but is disabled until the required information is valid.

### 7. Booking Confirmation

When a customer submits a valid booking:

1. The frontend sends the booking information to the backend.
2. The backend validates the booking.
3. The backend checks lesson availability.
4. The backend saves the order in MongoDB Atlas.
5. The backend updates the available spaces.
6. The frontend displays a booking confirmation.

The confirmation includes:

- Customer name
- Phone number
- Number of lessons booked
- Total price
- Booking ID

After a successful booking, the frontend retrieves the latest lesson availability from the backend.

### 8. Lesson Availability

Available spaces are retrieved from MongoDB through the backend API.

The displayed availability changes immediately when lessons are added to or removed from the shopping cart.

The backend checks availability before confirming bookings.

Overbooking is prevented by the backend.

### 9. Lesson Images

Each lesson has an image served by the Express.js backend.

Images are retrieved using URLs such as:

https://cst3144-after-school-activities-backend.onrender.com/images/1001.jpg

The backend returns a 404 response when an image does not exist.

## Frontend and Backend Communication

The frontend communicates with the Express.js backend using the JavaScript Fetch API.

### GET /lessons

Retrieves all lesson information from MongoDB Atlas.

The frontend uses the response to display the available activities.

### POST /orders

Submits customer bookings to the backend.

Example request:

```json
{
  "name": "Test Student",
  "phone": "12345678",
  "lessonIds": [1001]
}
```

The backend processes the booking and returns the confirmation details.

After a successful booking, the frontend calls GET `/lessons` again to refresh availability.

## Project Structure

```text
CST3144-After-School-Activities-Frontend/
│
├── index.html
├── style.css
└── README.md
```

### index.html

Contains:

- Website HTML structure
- Vue.js application
- Lesson listing
- Search and sorting functionality
- Shopping cart
- Checkout form
- Validation
- API communication
- Booking confirmation

### style.css

Contains the website's styling, including:

- Page layout
- Header
- Lesson cards
- Buttons
- Shopping cart
- Checkout form
- Responsive design

### README.md

Contains documentation about the frontend application.

## Running the Frontend Locally

1. Clone or download the frontend GitHub repository.
2. Open the project folder in Visual Studio Code.
3. Open `index.html` using a local development server, such as VS Code Live Server.
4. Ensure an internet connection is available for Vue.js, Font Awesome and the deployed backend.

The frontend uses Vue.js through a CDN, so no frontend npm installation is required.

## Deployment

The frontend is deployed using GitHub Pages.

The backend is hosted separately using Render.

MongoDB Atlas stores lesson information and customer bookings.

## Website Design

LearnHub uses:

- Black backgrounds
- White text
- Orange accent colours
- Responsive lesson cards
- Lesson images
- Clear navigation
- Shopping cart and checkout sections

The website uses an external stylesheet named `style.css`.

## Security

The frontend does not contain MongoDB credentials or administrator API keys.

Administrator-only lesson updates are protected by authentication on the backend.

Customer booking information is validated before submission.

The backend performs additional validation and prevents overbooking.

## Testing

The following functionality has been tested:

- Displaying lessons
- Searching lessons
- Sorting lessons
- Adding lessons to the cart
- Removing lessons from the cart
- Updating displayed availability
- Disabling Add to Cart when availability reaches zero
- Shopping cart navigation
- Checkout validation
- Submitting bookings
- Displaying booking confirmations
- Communicating with the deployed backend

## Coursework Information

**Module:** CST3144 — Full Stack Development

**Academic Year:** 2026–2027

**Project:** After-School Activities

**Application Name:** LearnHub