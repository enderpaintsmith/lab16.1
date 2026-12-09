# Lab 16.1 — Full-Stack Integration Analysis

## 1. CORS Explained

CORS stands for Cross-Origin Resource Sharing. It is a browser security mechanism that controls whether a web application can access resources from a different origin. In a typical MERN application, the React frontend and Express backend may run on different ports or domains. For example, React might run on localhost:5173 while Express runs on localhost:3001. Even though both are running locally, the different ports make them separate origins.

One way to resolve this issue is to install the `cors` middleware in Express and configure it to allow requests from the frontend's origin. This gives the developer control over which origins can access the API.

Another solution is to configure a development proxy. Instead of React communicating directly with the backend, the development server forwards API requests to Express. This avoids cross-origin requests from the browser's perspective. However, a development proxy does not automatically resolve CORS issues after deployment.

I encountered this issue while deploying my capstone project, E-ZINE, and resolved it by configuring the backend to allow both local and production frontend origins.

## 2. Environment Management

Hardcoding API URLs into React components makes an application less flexible. The API URL used during development may be different from the one used in production. Environment variables allow developers to change these values without modifying the application code.

In Create React App, variables such as `REACT_APP_API_URL` can be defined in a `.env` file and accessed through `process.env`. In Vite, the equivalent is `VITE_API_URL`, accessed through `import.meta.env`.

On the backend, the `dotenv` package loads environment variables such as database connection strings and JWT secrets into `process.env`. These sensitive values should remain on the server, and `.env` files containing secrets should be excluded from GitHub. Frontend environment variables are not private because they can be included in the application's build.

## 3. Data Fetching Trade-offs

Both `fetch` and `axios` allow developers to make HTTP requests. One major advantage of Axios is its support for interceptors.

Interceptors allow developers to handle common request and response logic in one place. For example, an interceptor can automatically attach an authentication token to outgoing requests or handle unauthorized responses consistently.

While similar functionality can be implemented using a custom fetch function, Axios provides these features directly. For a larger application with multiple protected endpoints, this can reduce repetitive code and make API communication easier to maintain.
