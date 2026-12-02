# Lab 1: Full-Stack Integration Analysis

**Author:** Darshita Vaghela

## 1. CORS Explained

CORS stands for Cross-Origin Resource Sharing. It is a security feature implemented by web browsers that controls whether a frontend application can access resources from a different origin.

In a typical MERN stack application, React and Express often run on different ports during development. For example, React might run on `localhost:5173`, while the Express backend runs on `localhost:3000`. Since they have different origins, the browser may block requests from React to Express if the backend does not allow them.

There are two common ways to solve this problem during local development.

First, we can install and configure the CORS middleware in Express. By specifying the frontend origin, the backend can allow requests from the React application.

Second, we can configure a proxy in the React development server. The proxy forwards API requests to the backend server, making communication easier during development without requiring the frontend to use the backend's full URL.

## 2. Environment Management

Hardcoding API URLs directly into React code is not a good practice because URLs may change between development, testing, and production environments. Updating URLs in multiple files can also make the application difficult to maintain.

Environment variables solve this problem by keeping configuration values separate from application code.

On the React client, we can create a `.env` file and define variables using the `REACT_APP_` prefix, such as `REACT_APP_API_URL`. We can then access the variable using `process.env.REACT_APP_API_URL` in a Create React App project.

On the Express server, we can use a `.env` file to store configuration values such as the port number, database connection string, and secret keys. The `dotenv` package loads these variables into `process.env`, allowing the server to access them without hardcoding sensitive information.

Environment files containing secrets should be added to `.gitignore` and should never be pushed to GitHub. Also, frontend environment variables are visible in the browser after the application is built, so they should never contain passwords or private API secrets.

## 3. Data Fetching Trade-offs

Both the native Fetch API and Axios can make HTTP requests to a backend server. However, one important advantage of Axios is its built-in request and response interceptors.

Interceptors allow developers to handle common tasks in one place instead of repeating the same code throughout the application. For example, we can automatically attach an authentication token to every request or handle expired authentication sessions in a consistent way.

Axios also automatically converts JSON response data and provides convenient error handling for HTTP error status codes.

For a complex application with multiple API requests, authentication, and error handling, Axios can make the code cleaner and easier to maintain.

## Conclusion

Connecting React and Express requires proper configuration and good development practices. Understanding CORS, using environment variables, and choosing an appropriate data-fetching method help create applications that are secure, flexible, and easier to maintain.