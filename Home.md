# Project Banana
## WIKI MAY BE SLIGHTLY OUTDATED DUE TO MINOR CHANGES OR OVERHAUL
Project Banana is a full-stack web application for publishing articles. It allows users to create an account, log in, create articles, and browse articles created by other users. The project basically consists of the following files:

- `server.js`: The main server file that sets up the Express app and connects to the MongoDB database.
- `routes/articles.js`: Defines the API routes for creating, editing, and fetching articles.
- `middleware/authMiddleware.js`: Middleware for checking if a user is authenticated and an admin.
- `middleware/requireAuth.js`: Middleware for checking if a user is authenticated.
- `models/article.js`: The Mongoose schema and model for an article.
- `models/User.js`: The collection of mock users for testing purposes.
- `views/`: Contains the Handlebars templates for rendering the frontend.

The backend of the application is built with Node.js and Express, and uses MongoDB for data storage. User authentication is handled with JSON Web Tokens (JWT).

To start the application, simply run `node server.js` in the terminal. Once the server is running, you can visit `http://localhost:1234` in your browser to view the application.

Happy reading!
