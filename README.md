# LearnHub — CST3144 Full Stack Development Coursework

LearnHub is an after-school activities booking website developed using Vue.js, HTML, CSS, JavaScript, Express.js and MongoDB Atlas.

The website allows students and parents to browse lessons, search for activities, select teachers, sort lessons, add activities to a shopping cart and complete bookings.

This repository contains the **frontend application**.

## 1. Project Links

**Frontend GitHub Repository:**

https://github.com/pranaypoheithh-22/CST3144-After-School-Activities-Frontend

**Backend GitHub Repository:**

https://github.com/pranaypoheithh-22/CST3144-After-School-Activities-Backend

**Live Frontend — GitHub Pages:**

https://pranaypoheithh-22.github.io/CST3144-After-School-Activities-Frontend/

**Live Backend — Render:**

https://m01013276-learnhub-cst3144-qikr.onrender.com

The Render backend URL includes my student number, as required by the coursework.

## 2. Technologies Used

- **HTML5:** Website structure.
- **CSS3:** Website design and responsive layout.
- **JavaScript:** Application functionality and validation.
- **Vue.js 3:** Reactive interface and shopping cart.
- **Fetch API:** Communication between frontend and backend.
- **Express.js:** Backend API.
- **MongoDB Atlas:** Storage of lessons and bookings.
- **Git and GitHub:** Version control.
- **GitHub Pages:** Frontend hosting.
- **Render:** Backend hosting.

Vue.js and Font Awesome are loaded through CDNs.

## 3. Frontend Features

### Lesson Display

LearnHub displays 10 after-school lessons retrieved from MongoDB through the Express API.

Each lesson shows its subject, teacher, location, price, available spaces and image.

Vue's `v-for` directive is used to display the lesson cards dynamically.

### Backend Search

Users can search for lessons by subject, teacher or location. The backend can also search price and available-space values.

The frontend sends a GET request to `/lessons?search=...`, and Express returns matching lessons.

### Teacher Selection

Users can select a teacher from a dropdown menu and display that teacher's lessons.

The dropdown is generated automatically from the teacher names returned by MongoDB.

### Lesson Sorting

Lessons can be sorted by subject, teacher, location, price and available spaces.

Ascending and descending sorting are implemented using Vue computed properties.

### Shopping Cart

Users can add lessons to the cart, view selected lessons, remove lessons and see the total price.

Adding a lesson decreases its displayed availability. Removing it restores the displayed availability.

Lessons with no remaining spaces cannot be added to the cart.

### Checkout Validation

Customers must enter a valid name and phone number.

The name field accepts letters and spaces. The phone field accepts digits only.

Vue's `v-model` directive keeps the form inputs synchronized with application data.

The Confirm Booking button is disabled when the information is invalid.

### Booking Confirmation

After a successful booking, LearnHub displays the customer's name, phone number, number of lessons booked, total price and booking ID.

The frontend reloads the lesson data to display updated availability.

## 4. Frontend and Backend Communication

LearnHub uses the JavaScript Fetch API to communicate with Express.

| API endpoint | Method | Purpose |
|---|---|---|
| `/lessons` | GET | Retrieve all lessons |
| `/lessons?search=...` | GET | Search lessons using the backend |
| `/orders` | POST | Prepare a booking |
| `/lessons/:id` | PUT | Confirm a pending booking and update availability |
| `/enrolment/:lessonid` | GET | Count confirmed enrolments |
| `/images/:id.jpg` | GET | Retrieve lesson images |

### Booking Process

The updated frontend uses a two-step booking process:

1. The customer selects lessons and enters valid details.
2. The frontend sends a POST request to `/orders` with `bookingFlow: "two-step"`.
3. The backend checks lesson availability, calculates the total and creates a pending booking.
4. The backend returns a booking ID and confirmation token.
5. The frontend sends a PUT request to `/lessons/:id` to confirm the booking.
6. The backend verifies the token and updates the booking and available spaces using a MongoDB transaction.
7. The frontend displays the confirmation and refreshes the lessons.

The confirmation endpoint prevents the same booking from deducting spaces twice.

## 5. Vue.js Features Used

The application uses:

- `v-model` for form inputs, search and dropdowns.
- `v-for` for displaying lessons and cart items.
- `v-if` and `v-else` for conditional content.
- `@click` for button interactions.
- `:disabled` for controlling button availability.
- Computed properties for sorting, filtering, cart totals and validation.
- Methods for API requests, shopping-cart operations and checkout.

## 6. Project Structure

**Frontend repository:**

- `index.html` — HTML structure, Vue application and API communication.
- `style.css` — Website styling and responsive layout.
- `README.md` — Project documentation.

The frontend uses an external CSS stylesheet.

## 7. Running the Frontend Locally

1. Clone or download the frontend repository.
2. Open the folder in Visual Studio Code.
3. Start the local Express backend on port 3000.
4. Open `index.html` using VS Code Live Server.
5. Test the website in a browser.

For local testing, the frontend connects to `http://localhost:3000`.

When deployed online, it connects to the Render backend listed above.

No frontend npm installation is required because Vue.js is loaded from a CDN.

## 8. Security and Validation

The frontend does not store MongoDB credentials or administrator API keys.

Customer information is validated in both the frontend and backend.

Administrator lesson updates require authentication.

The backend checks availability before confirming bookings and uses MongoDB transactions to prevent partial updates.

Pending booking confirmations have an expiry period. Retry information is held in the open browser page, so refreshing during an unfinished booking can interrupt the retry process.

## 9. Testing

The following features have been tested:

- Retrieving all 10 lessons.
- Displaying teacher names.
- Backend lesson search.
- Teacher filtering.
- Ascending and descending sorting.
- Adding and removing cart items.
- Calculating cart totals.
- Checkout validation.
- Single-lesson and multiple-lesson bookings.
- Updating available spaces.
- Rejecting overbooking.
- Rejecting invalid confirmation tokens.
- Preventing repeated confirmation from deducting spaces twice.
- Rejecting unauthorized administrator updates.
- Accepting authorized administrator updates.
- Retrieving enrolment counts.
- Connecting the deployed frontend to Render and MongoDB Atlas.

Booking and security tests were performed using a separate test database. Live production booking has not been tested.

## 10. Website Design

LearnHub uses a black background, white text and orange accents.

The website includes lesson cards, teacher selection, sorting controls, a shopping cart and a checkout form.

The design is managed through `style.css`.

## 11. Coursework Information

**Module:** CST3144 — Full Stack Development

**Academic Year:** 2026–2027

**Project:** After-School Activities

**Application Name:** LearnHub

**Student Number:** M01013276