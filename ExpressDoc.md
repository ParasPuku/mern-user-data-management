# Express.js Interview Questions and Answers

This document covers commonly asked Express.js interview questions with concise answers, examples, and notes from this MERN app backend.

## How to Use This Document

Use this file for:

- Express.js interview preparation
- understanding middleware and routing
- revising REST API concepts
- explaining backend architecture
- preparing app-specific answers from this project
- reviewing security, error handling, auth, uploads, and production concerns

## Express Basics

### 1. What is Express.js?

Express.js is a minimal and flexible web framework for Node.js.

It is used to build:

- REST APIs
- web servers
- backend services
- middleware-based request pipelines

Interview answer:

```text
Express.js is a Node.js web framework that simplifies building APIs by providing routing, middleware, request/response helpers, and error handling support.
```

### 2. Is Express.js part of Node.js?

No.

Node.js is the runtime. Express.js is a third-party framework installed from npm.

In this app:

```json
"express": "^5.1.0"
```

### 3. Why use Express.js?

Reasons:

- simple route handling
- middleware support
- easy REST API creation
- large ecosystem
- integrates well with MongoDB, Redis, JWT, file uploads
- flexible project structure

### 4. How to create a basic Express server?

```js
import express from 'express';

const app = express();

app.get('/api/health', (req, res) => {
  res.json({ status: 'ok' });
});

app.listen(5001, () => {
  console.log('Server running');
});
```

### 5. How is Express used in this app?

Important files:

```text
backend/src/app.js
backend/src/server.js
backend/src/routes
backend/src/controllers
backend/src/middleware
```

`app.js` creates and configures the Express app.

`server.js` connects MongoDB and starts the HTTP server.

## app.js and server.js

### 6. Why separate app.js and server.js?

Separation improves testability and maintainability.

`app.js`:

```text
creates Express app
registers middleware
registers routes
registers error handlers
```

`server.js`:

```text
connects database
starts listening on port
handles graceful shutdown
```

Interview answer:

```text
Keeping app.js and server.js separate allows the Express app to be imported for tests without starting the server. server.js handles runtime concerns like database connection and listen().
```

### 7. What does app.listen do?

`app.listen` starts the HTTP server.

Example:

```js
app.listen(env.port, () => {
  console.log(`API server running on port ${env.port}`);
});
```

### 8. What is Helmet(Security)?
- What it does: Secures your Express apps by automatically setting various HTTP response headers.
- Primary Use Cases: Prevents common vulnerabilities like cross-site scripting (XSS) attacks, clickjacking, and unauthorized data leakage.
- How it works: It acts on HTTP responses sent from your server to the client.

### 9. What is Morgan (Logging)?
- What it does: Logs incoming HTTP requests to your terminal or server console.
- Primary Use Cases: Helps you debug APIs, monitor server activity, and track route status. It prints details like the HTTP method, route, response status code, and response time.
- How it works: It acts on HTTP requests as they come into your server.

### 10. What are ways to secure an API or backend?

Securing an API or backend is not one single thing. It is a layered approach.

Interview answer:

```text
To secure an API, I would use HTTPS, authentication, authorization, input validation, rate limiting, secure headers, strict CORS, secure cookies, proper error handling, logging, and database-level protections. I would also never trust the frontend because API calls can be made directly from Postman, curl, scripts, or another client.
```

Most important backend security practices:

- use HTTPS in production
- store secrets in environment variables
- use authentication for protected routes
- use authorization for role-based access
- use rate limiting for login, OTP, and public APIs
- use Helmet for secure HTTP headers
- configure CORS with allowed origins only
- use secure HTTP-only cookies for sensitive tokens
- protect against CSRF when using cookies
- keep JWT/access tokens short-lived
- use refresh token rotation for long sessions
- validate and sanitize request body, params, and query
- hash passwords using bcrypt or argon2
- use database indexes and constraints
- log suspicious activity


#### 1. Authentication

Authentication checks who the user is.

Example:

```text
Login user
Verify JWT/session
Attach user/account to req
```

In Express:

```js
app.use('/api/users', requireAuth, userRoutes);
```

#### 2. Authorization

Authorization checks what the user is allowed to do.

Example:

```js
app.delete('/api/users/:id', requireAuth, requireAdmin, deleteUser);
```

Important interview point:

```text
Frontend role checks are only for UX. Backend authorization is the real security.
```

#### 3. Validate inputs

Never trust `req.body`, `req.params`, or `req.query`.

Bad:

```js
await User.findByIdAndUpdate(req.params.id, req.body);
```

Better:

```js
const { name, email } = req.body;

if (!name || !email) {
  throw httpError(400, 'Name and email are required');
}
```

Validation helps prevent:

- invalid data
- injection attacks
- unexpected server errors
- mass assignment bugs

#### 4. Rate limiting

Rate limiting protects APIs from brute-force and abuse.

Rate limiting is a technique used to limit the number of times a user can interact with a website, app, or API within a specific timeframe.

Rate limiting is primarily part of the Express layer of your application. It works as middleware that intercepts incoming requests before they reach your logic or database, tracking request counts.

Common routes to rate limit:

- login
- signup
- OTP request
- password reset
- public search APIs

Example:

```js
import rateLimit from 'express-rate-limit';

const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 5,
  standardHeaders: true,
  legacyHeaders: false,
  handler: (req, res) => {
    return res.status(429).json({
      success: false,
      statusCode: 429,
      message: 'Too many login attempts. Please try again after 15 minutes.'
    });
  }
});

app.use('/api/auth/login', loginLimiter);
```

#### How will we send the response to the client once the max limit is reached?

When the user reaches the maximum limit, `express-rate-limit` stops the request before it reaches the login controller and sends the response from the `handler`.

Response sent to frontend:

```json
{
  "success": false,
  "statusCode": 429,
  "message": "Too many login attempts. Please try again after 15 minutes."
}
```

Important interview answer:

```text
If the limit is not reached, the request goes to the next middleware or controller.
If the limit is reached, the rate limiter sends 429 Too Many Requests and the actual API logic does not run.
```

How they work together:
- Express (The Gatekeeper): You use Express middleware like express-rate-limit to define how many requests a user can make (e.g., 100 requests per hour).

- MongoDB (The Storage): By default, Express stores these limits in memory. If you have multiple server instances or need to persist rate limits over time (or across server restarts), you use MongoDB to store the request counts and timestamps. Packages like rate-limit-mongo connect Express to MongoDB for this exact purpose.

#### 5. Helmet security headers

Helmet sets secure HTTP headers.

Example:

```js
import helmet from 'helmet';

app.use(helmet());
```

It helps reduce risks like:

- clickjacking
- MIME sniffing
- some XSS-related browser issues
- technology fingerprinting

#### 6. Strict CORS

Do not allow every origin in production.

Bad:

```js
app.use(cors());
```

Better:

```js
app.use(
  cors({
    origin: ['https://myfrontend.com'],
    credentials: true
  })
);
```

#### 7. Secure cookies and tokens

For browser apps, store sensitive auth tokens in HTTP-only cookies.

Example:

```js
res.cookie('auth_token', token, {
  httpOnly: true,
  secure: process.env.NODE_ENV === 'production',
  sameSite: 'lax',
  maxAge: 15 * 60 * 1000
});
```

Important:

```text
HTTP-only cookie protects token from JavaScript access, but you still need CSRF protection for sensitive cookie-based requests.
```

#### 8. Safe error handling

Do not expose stack trace in production.

Bad:

```js
res.status(500).json({ error: error.stack });
```

Better:

```js
res.status(500).json({ message: 'Internal server error' });
```

#### 9. File upload security

For uploads, validate:

- file type
- file size
- file extension
- storage location
- generated filename

Never blindly trust uploaded files.

#### 10. Strong final interview answer

```text
I secure an API in layers. First, I use HTTPS, authentication, and authorization. Then I validate all input, add rate limiting, configure CORS strictly, use Helmet headers, secure cookies, safe JWT expiry, and CSRF protection where needed. I also hide production stack traces, validate file uploads, store secrets in env variables, log suspicious activity, and enforce database constraints. Most importantly, I never trust the frontend as the security boundary.
```

### 11. What is Multer (File Uploads)?
- What it does: Handles multipart/form-data, which is the format used when users upload files.
- Primary Use Cases: Uploading profile pictures, PDFs, resumes, or any other media to your server.
- How it works: It processes the incoming request body, parses the file, and makes it accessible in your controller (e.g., via req.file or req.files) so you can save it to disk or a storage service.

### 12. What is CORS? 
the easiest and most production-ready way to handle CORS is by using the official cors middleware package from npm.

By default, Express blocks cross-origin requests. 
Implementing the cors package configures the necessary HTTP headers (like Access-Control-Allow-Origin) so your frontend can communicate with your API.

Step 1: Install the Package - npm install cors
Step 2: Step 2: Implement CORS in Your Code
Depending on your application's security needs, you can configure CORS globally, restrict it to specific origins, or apply it to a single route.

Option A: Allow Everything (Development Only)
This opens your API to any website on the internet. It is fine for quick testing but dangerous for production.
```js
const express = require('express');
const cors = require('cors');

const app = express();

// Enable all CORS requests
app.use(cors()); 

app.get('/api/data', (req, res) => {
  res.json({ message: 'Accessible from any domain!' });
});
```


Option B: Restrict to Specific Domains (Production Recommended)
This limits API access strictly to your trusted frontend application

```js
const express = require('express');
const cors = require('cors');

const app = express();

const corsOptions = {
  origin: 'https://myfrontendapp.com', // Only allow this domain
  methods: ['GET', 'POST', 'PUT', 'DELETE'], // Allowed HTTP methods
  optionsSuccessStatus: 200 // For legacy browser compatibility (IE11)
};

// Apply CORS with options globally
app.use(cors(corsOptions));
```

Option C: Dynamic Whitelist (Multiple Domains)
If you have a development frontend (like localhost:3000) and a production frontend, use an array or a function validator.
```js
const whitelist = ['http://localhost:3000', 'https://myfrontendapp.com'];

const corsOptions = {
  origin: function (origin, callback) {
    // !origin allows server-to-server requests (like Postman or curl)
    if (!origin || whitelist.indexOf(origin) !== -1) {
      callback(null, true);
    } else {
      callback(new Error('Blocked by CORS policy'));
    }
  }
};

app.use(cors(corsOptions));
```

Option D: Enable CORS for a Single Route
If only one specific endpoint needs to be shared publicly, apply the middleware to that route directly instead of using app.use().

```js
// Public endpoint
app.get('/api/public-stats', cors(), (req, res) => {
  res.json({ stats: 'public info' });
});

// Private endpoint (Still blocked for cross-origin requests)
app.get('/api/private-dashboard', (req, res) => {
  res.json({ data: 'secure info' });
});
```


### 13. What is app.disable('x-powered-by')?

It removes the `X-Powered-By: Express` header.

In this app:

```js
app.disable('x-powered-by');
```

Why?

```text
It reduces technology fingerprinting and avoids exposing that the app uses Express.
```

## Middleware

### 14. What is middleware in Express?

Middleware is a function that runs between request and response.

Signature:

```js
(req, res, next) => {}
```

Middleware can:

- read request
- modify request
- modify response
- end response
- call next middleware

### 15. What is next()?

`next()` passes control to the next middleware or route handler.

Example:

```js
const logger = (req, res, next) => {
  console.log(req.method, req.url);
  next();
};
```

If `next()` is not called and response is not sent, request can hang.

### 16. Types of middleware?

Common types:

- application-level middleware
- router-level middleware
- error-handling middleware
- built-in middleware
- third-party middleware

### 17. Application-level middleware example?

In this app:

```js
app.use(helmet());
app.use(cors(...));
app.use(express.json({ limit: '1mb' }));
app.use(cookieParser());
```

These apply globally.

### 18. Router-level middleware example?

In this app:

```js
userRoutes.use(requireAuth);
```

This means all `/api/users` routes require authentication.

### 19. Error-handling middleware signature?

Error middleware has four parameters:

```js
(error, req, res, next) => {}
```

Example:

```js
export const errorHandler = (error, req, res, next) => {
  res.status(error.statusCode || 500).json({
    message: error.message || 'Internal server error'
  });
};
```

The key thing to understand is that you don't call errorHandler directly from your routes. Express recognizes it automatically because it has 4 parameters, and routes trigger it indirectly by calling next(err).

How it actually works

1. Register it last, after all routes

```js
app.use('/users', userRoutes);
app.use('/products', productRoutes);

// Must be registered AFTER all other app.use()/routes
app.use(errorHandler);
```

Express inspects the function's arity (parameter count). A 4-arg function is treated as error-handling middleware and is skipped during normal request processing — it only gets invoked when something calls next(err).

2. In your routes, pass errors to next()
```js
app.get('/users/:id', async (req, res, next) => {
  try {
    const user = await User.findById(req.params.id);
    if (!user) {
      const err = new Error('User not found');
      err.statusCode = 404;
      throw err;
    }
    res.json(user);
  } catch (err) {
    next(err); // <-- this is what triggers errorHandler
  }
});
```

When you call next(err) with an argument, Express skips all remaining regular middleware/routes and jumps straight to the nearest error-handling middleware — your errorHandler.

3. Async routes need explicit try/catch (or a wrapper)

Express doesn't automatically catch rejected promises in older versions (Express 5 fixes this natively). A common pattern is a wrapper to avoid repeating try/catch everywhere:

```js
const asyncHandler = (fn) => (req, res, next) => {
  Promise.resolve(fn(req, res, next)).catch(next);
};

app.get('/users/:id', asyncHandler(async (req, res) => {
  const user = await User.findById(req.params.id);
  if (!user) {
    const err = new Error('User not found');
    err.statusCode = 404;
    throw err;
  }
  res.json(user);
}));
```

Here, any thrown error (or rejected promise) inside the async function gets caught by .catch(next) and forwarded to errorHandler automatically.

4. Synchronous errors are caught automatically

If your route handler is synchronous and throws, Express (even v4) catches it and routes it to the error handler without you needing next(err):

```js
app.get('/sync-error', (req, res) => {
  throw new Error('Something broke'); // Express catches this automatically
});
```

So the "calling" isn't explicit — it's Express's routing mechanism that funnels any error passed to next() (or thrown synchronously, or via the async wrapper) into your error-handling middleware, as long as it's registered after your routes.


### 20. Built-in Express middleware?

Examples:

```js
express.json()
express.urlencoded()
express.static()
```

In this app:

```js
app.use(express.json({ limit: '1mb' }));
app.use(express.urlencoded({ extended: true }));
app.use('/uploads', express.static(uploadsDir));
```

### 21. Third-party middleware examples?

This app uses:

- `helmet`
- `cors`
- `express-rate-limit`
- `cookie-parser`
- `morgan`
- `multer`

## Request and Response

### 22. What is req?

`req` is the request object.

It contains:

- `req.body`
- `req.params`
- `req.query`
- `req.cookies`
- `req.headers`
- `req.file`
- custom fields like `req.account`

### 23. What is res?

`res` is the response object.

Common methods:

```js
res.json()
res.status()
res.send()
res.cookie()
res.clearCookie()
res.redirect()
```

### 24. What is req.body?

`req.body` contains parsed request body.

Example:

```js
const { email, password } = req.body;
```

Requires:

```js
app.use(express.json());
```

### 25. What is req.params?

Route params are dynamic parts of URL.

Example route:

```js
userRoutes.get('/:id', getUserById);
```

Access:

```js
req.params.id
```

### 26. What is req.query?

Query params come after `?`.

Example:

```text
/api/users?page=1&limit=5&status=active
```

Access:

```js
req.query.page
req.query.limit
req.query.status
```

### 27. What is res.json?

`res.json()` sends JSON response.

Example:

```js
res.json({
  data: users
});
```

It also sets content type to JSON.

### 28. What is res.status?

It sets HTTP status code.

Example:

```js
res.status(201).json({
  data: user
});
```

### 29. What is res.cookie?

It sets cookie in response.

In this app:

```js
res.cookie(env.authCookieName, token, {
  httpOnly: true,
  sameSite: 'lax',
  maxAge: env.authCookieMaxAgeMs,
  path: '/'
});
```

This sends a `Set-Cookie` response header.

## Routing

### 30. What is routing in Express?

Routing maps HTTP method and URL path to handler function.

Example:

```js
app.get('/api/health', handler);
app.post('/api/auth/signup', signUp);
```

### 31. What is Express Router?

`Router` creates modular route handlers.

Example:

```js
import { Router } from 'express';

export const authRoutes = Router();

authRoutes.post('/signup', signUp);
```

### 32. Why use Router?

Benefits:

- keeps routes organized
- separates features
- allows router-level middleware
- improves maintainability

This app has:

```text
authRoutes
userRoutes
teamRoutes
skillRoutes
adminRoutes
```

### 33. What is route chaining?

Express supports chaining multiple handlers on same path.

In this app:

```js
userRoutes
  .route('/:id')
  .get(getUserById)
  .patch(updateUser)
  .delete(requireRole('admin'), deleteUser);
```

### 34. Can one route have multiple middleware?

Yes.

Example from this app:

```js
authRoutes.post(
  '/profile/avatar',
  requireAuth,
  uploadAvatar.single('avatar'),
  uploadProfileAvatar
);
```

Order:

```text
requireAuth -> uploadAvatar.single -> uploadProfileAvatar
```

### 35. Why middleware order matters?

Express executes middleware in registration order.

Example:

```js
app.use(express.json());
app.use('/api/users', userRoutes);
```

`express.json()` must run before routes that need `req.body`.

## REST API

### 36. What is REST API?

REST API exposes resources using HTTP methods.

Example:

```text
GET /api/users
POST /api/users
GET /api/users/:id
PATCH /api/users/:id
DELETE /api/users/:id
```

### 37. HTTP methods in REST?

- `GET`: read
- `POST`: create/action
- `PUT`: replace
- `PATCH`: partial update
- `DELETE`: remove

### 38. Common HTTP status codes?

- `200`: OK
- `201`: Created
- `204`: No Content
- `400`: Bad Request
- `401`: Authentication required
- `403`: Forbidden
- `404`: Not Found
- `409`: Conflict
- `429`: Too Many Requests
- `500`: Internal Server Error

### 39. Difference between PUT and PATCH?

`PUT` usually replaces the entire resource.

`PATCH` partially updates resource.

Example:

```text
PUT /api/users/:id/profile
PATCH /api/users/:id
```

### 40. What are the HTTP Status codes?
HTTP status codes are 3-digit numbers sent by a server to a client to show the outcome of a request. In Node.js (using Express or native HTTP), you send these using res.status(code). They are split into five groups: 1xx (Info), 2xx (Success), 3xx (Redirect), 4xx (Client Error), and 5xx (Server Error).

1xx: Informational<br/>
The server got the request and is working on it.
- 100 Continue: Keep going, the server likes the first part of the request.
- 101 Switching Protocols: The server is changing protocols (like upgrading to WebSockets).

2xx: Success <br/>
The request worked fine.
- 200 OK: Standard success. The data is coming back.
- 201 Created: A new item was successfully made (e.g., after a database .save() or POST request).
- 202 Accepted: Request accepted, but work is still happening in the background.204 No Content: Success, but there is no data to send back (e.g., after a DELETE request).

3xx: Redirection <br/>
Extra steps are needed to finish the request.
- 301 Moved Permanently: This page has a new permanent address.
- 302 Found / Moved Temporarily: The page is temporarily at a different URL.
- 304 Not Modified: The client's cached version is still fresh; no need to resend data.

4xx: Client Errors<br/>
The request had bad data or came from an unapproved source.
- 400 Bad Request: The server cannot understand the syntax or data sent.
- 401 Unauthorized: Missing or bad login credentials.
- 403 Forbidden: The server knows who you are, but you don't have permission.
- 404 Not Found: The requested route or file does not exist on the server.
- 409 Conflict: Request conflicts with current server state (like creating a user with an email that already exists).
- 422 Unprocessable Entity: The syntax was fine, but the data logic failed validation.
- 429 Too Many Requests: Rate-limiting kicked in; slow down.

5xx: Server Errors<br/>
The request was fine, but the server broke down or crashed while trying to handle it.
- 500 Internal Server Error: A general catch-all for an unhandled bug or code crash on the backend.
- 502 Bad Gateway: The Node.js server got an invalid response from an upstream server.
- 503 Service Unavailable: The server is overloaded or down for maintenance.
- 504 Gateway Timeout: The server took too long to reply to a downstream proxy.

### 41. What is controller in Express?

Controller handles request logic.

Example:

```js
export const getUsers = asyncHandler(async (req, res) => {
  const users = await User.find({ owner: req.account._id });
  res.json({ data: users });
});
```

### 42. Why separate routes and controllers?

Routes should define URL structure.

Controllers should handle request behavior.

This keeps code cleaner.

Example:

```text
routes/userRoutes.js -> route definitions
controllers/userController.js -> business/request logic
```

### 43. What is service layer?

Service layer contains reusable business logic outside controller.

In this app:

```text
backend/src/services/otpService.js
```

OTP generation/storage/verification is not inside route file.

## Async Error Handling

### 44. Problem with async errors in Express?

If async route throws/rejects, Express must receive the error.

Without handling:

```js
app.get('/users', async (req, res) => {
  throw new Error('Failed');
});
```

Depending on Express version and setup, errors may become unhandled or need forwarding.

### 45. What is asyncHandler?

`asyncHandler` wraps async functions and sends errors to `next`.

Example:

```js
export const asyncHandler = (handler) => (req, res, next) =>
  Promise.resolve(handler(req, res, next)).catch(next);
```

Use:

```js
export const getUsers = asyncHandler(async (req, res) => {
  const users = await User.find();
  res.json({ data: users });
});
```

### 46. Why use asyncHandler?

Benefits:

- avoids repeated try/catch
- forwards errors to centralized error handler
- keeps controllers clean

## Error Handling

### 47. How error handling works in this app?

Flow:

```text
controller throws error
asyncHandler catches
next(error)
errorHandler builds response
client receives JSON error
```

### 48. What is notFound middleware?

It handles unknown routes.

In this app:

```js
export const notFound = (req, _res, next) => {
  const error = new Error(`Route not found: ${req.originalUrl}`);
  error.statusCode = 404;
  next(error);
};
```

### 49. Why notFound comes before errorHandler?

Unknown routes are converted into 404 errors first.

Then `errorHandler` sends response.

```js
app.use(notFound);
app.use(errorHandler);
```

### 50. How does errorHandler handle Mongoose errors?

In this app:

- `ValidationError` -> 400
- `CastError` -> 400
- duplicate key `11000` -> 409
- Multer errors -> 400

### 51. Why hide stack trace in production?

Stack traces can reveal:

- file paths
- code structure
- internal implementation
- sensitive details

In this app:

```js
if (env.nodeEnv !== 'production') {
  response.stack = error.stack;
}
```

## Authentication Middleware

### 52. How authentication middleware works?

In this app:

```text
backend/src/middleware/authMiddleware.js
```

Flow:

```text
read token from cookie/Bearer header
verify JWT
check expiry
load Account from MongoDB
attach req.account
call next()
```

### 53. Why attach req.account?

So downstream controllers can access logged-in account.

Example:

```js
User.find({ owner: req.account._id });
```

This supports per-account data isolation.

### 54. What is router-level auth?

Router-level auth applies middleware to all routes in a router.

Example:

```js
userRoutes.use(requireAuth);
```

All `/api/users` routes require authentication.

### 55. What is role middleware?

Role middleware checks authorization.

Example:

```js
.delete(requireRole('admin'), deleteUser)
```

Only admin can delete user.

## Cookies in Express

### 56. What is cookie-parser?

`cookie-parser` parses cookies from request headers.

In this app:

```js
app.use(cookieParser());
```

Then:

```js
req.cookies?.[env.authCookieName]
```

### 57. How Express sets cookie?

Using `res.cookie`.

Example:

```js
res.cookie('umd_auth', token, {
  httpOnly: true,
  sameSite: 'lax'
});
```

### 58. How Express clears cookie?

Using `res.clearCookie`.

Example:

```js
res.clearCookie('umd_auth', {
  httpOnly: true,
  sameSite: 'lax',
  path: '/'
});
```

### 59. Why path must match when clearing cookie?

Cookie clearing works by sending an expired cookie with matching options.

If `path`, `domain`, or other relevant options do not match, browser may keep original cookie.

## Security Middleware

### 60. What is CORS middleware?

CORS controls which frontend origins can call backend from browser.

In this app:

```js
app.use(
  cors({
    origin: env.corsOrigin.includes('*') ? true : env.corsOrigin,
    credentials: true
  })
);
```

### 61. Why credentials true?

Because this app uses cookie-based auth.

Frontend sends requests with:

```ts
credentials: 'include'
```

Backend must allow credentials:

```js
credentials: true
```

### 62. What is Helmet?

Helmet sets security-related HTTP headers.

In this app:

```js
app.use(helmet());
```

It helps reduce common security risks.

### 63. What is rate limiting?

Rate limiting restricts number of requests within a time window.

In this app:

```js
app.use(
  rateLimit({
    windowMs: env.rateLimitWindowMs,
    max: env.rateLimitMax,
    standardHeaders: true,
    legacyHeaders: false
  })
);
```

### 64. Why use rate limiting?

To reduce:

- brute force attacks
- OTP abuse
- API spam
- accidental high traffic

### 65. What is morgan?

Morgan logs HTTP requests. Morgan is a specialized HTTP request logging middleware for Node.js and Express. Morgan automatically tracks every single incoming HTTP request to your server and logs the details right when the server responds.

What is the Main Use of Morgan?<br/>
Morgan automatically intercepts the network traffic lifecycle to capture critical debugging telemetry without requiring manual code inside your routes. It tracks:

- HTTP Method (e.g., GET, POST, PUT)
- Target URL/Endpoint (e.g., /api/v1/users)
- HTTP Status Code (e.g., 200, 404, 500)
- Response Time (Exactly how many milliseconds the server took to respond)
- Content Length (Size of the payload sent back to the client)

Where and When Do We Use It in Node.js?<br/>
You inject Morgan as a global application-level middleware near the very top of your main entry file (usually server.js or app.js) so it acts as a gateway for all incoming API routes.

1. Quick Development Setup - During local development, you use it with the "dev" preset for clean, colorized terminal logs.

```js
const express = require('express');
const morgan = require('morgan'); // 1. Import Morgan

const app = express();

app.use(morgan('dev')); // 2. Enable colored developer logs globally

app.get('/api/items', (req, res) => {
  res.json({ success: true });
});

app.listen(3000);
```

Terminal Output Example on a Request:GET /api/items 200 4.123 ms - 16 (Colorized: Green for 200, yellow/red for errors)

2. Detailed Production Access Logs <br/>
In live staging or production, you typically change the format to "combined" to match standard Apache/Nginx web server access logs—capturing system specs, IP addresses, and user-agents.

```js
// Captures full production telemetry context
app.use(morgan('combined')); 
```


In this app:

```js
app.use(morgan(env.nodeEnv === 'production' ? 'combined' : 'dev'));
```

Use:

```text
debugging API requests
observability
request monitoring
```

### 66. What is Winston?
Winston is the most popular, versatile, and production-ready logging library for Node.js and Express.js applications. Instead of relying on basic console.log() statements—which lack flexibility and block the single-threaded Node.js event loop in production—Winston allows you to create highly configurable loggers that route structured application events to multiple destinations simultaneously.

Core Concepts of Winston

Winston's flexibility relies on three major building blocks:
- Transports: Storage mechanisms for your logs. You can send the same log entry to the Console during development, append it to a local File for storage, or stream it to cloud-based monitoring services (like Datadog or BetterStack).
- Log Levels: Severity filters based on the standard npm priorities (error, warn, info, http, verbose, debug, silly). You can filter out low-severity text from cluttering production logs.
- Formats: Structural configurations for the data. You can easily attach automated timestamps, colorize console logs for readability, or pipe text into structured JSON format for external parsing utilities.

Implementation Example in Express.js<br/>
To set up a custom Winston module to replace default console logging, configure a separate utility file:

```js
// logger.js
const { createLogger, format, transports } = require('winston');

const logger = createLogger({
  level: 'info', // Minimum severity level to log
  format: format.combine(
    format.timestamp({ format: 'YYYY-MM-DD HH:mm:ss' }),
    format.errors({ stack: true }), // Captures stack traces automatically
    format.json() // Ideal structure for log collectors
  ),
  transports: [
    new transports.Console({
      format: format.combine(format.colorize(), format.simple()) // Cleaner logs for terminal
    }),
    new transports.File({ filename: 'logs/error.log', level: 'error' }), // Error triage only
    new transports.File({ filename: 'logs/combined.log' }) // Full data repository
  ]
});

module.exports = logger;
```

You can then import this tailored logger directly inside your Express endpoints:

```js
// server.js
const express = require('express');
const logger = require('./logger'); // Import the utility config above
const app = express();

app.get('/api/users', (req, res) => {
  logger.info('Fetching user database records.'); // Standard tracking tracking
  
  try {
    // Database query here...
    res.send({ status: 'Success' });
  } catch (error) {
    logger.error('Database connection failed', error); // Routes stack trace to error.log
    res.status(500).send({ error: 'Internal Error' });
  }
});

app.listen(3000, () => {
  logger.info('Server running on port 3000');
});
```

Winston's default npm levels, in priority order (lower number = higher priority = more severe):

error: 0
warn: 1
info: 2
http: 3
verbose: 4
debug: 5
silly: 6

When you set level: 'info', you're telling Winston: "log this level and everything more severe than it (lower number)." It does not mean "only log info."

So with level: 'info':

logger.error() → ✅ logged (0 ≤ 2)
logger.warn() → ✅ logged (1 ≤ 2)
logger.info() → ✅ logged (2 ≤ 2)
logger.http() → ❌ not logged (3 > 2)
logger.debug() → ❌ not logged (5 > 2)

That's why logger.error('Something went wrong') still works and shows up — error is more severe than info, so it always passes the threshold when the level is set to info.

## Body Parsing and Static Files

### 67. Why use express.json limit?

This app uses:

```js
app.use(express.json({ limit: '1mb' }));
```

Why?

```text
To prevent very large JSON payloads from consuming memory.
```

### 68. What is express.urlencoded?

It parses URL-encoded form data.

Example:

```js
app.use(express.urlencoded({ extended: true }));
```

### 69. What is express.static?

It serves static files.

In this app:

```js
app.use('/uploads', express.static(uploadsDir));
```

Uploaded avatar files are accessible through `/uploads`.

## File Upload With Multer

### 70. What is Multer?

Multer is Express middleware for handling `multipart/form-data`.

Used for file uploads.

### 71. How upload route works in this app?

```js
authRoutes.post(
  '/profile/avatar',
  requireAuth,
  uploadAvatar.single('avatar'),
  uploadProfileAvatar
);
```

Flow:

```text
requireAuth verifies user
multer parses/stores avatar file
controller saves avatarUrl
```

### 72. Why validate uploads?

Risks without validation:

- huge files
- malicious files
- wrong file type
- storage abuse

Validate:

- MIME type
- extension
- size
- storage path

## CORS and Frontend Integration

### 73. Why frontend needs credentials include?

Because auth JWT is stored in HTTP-only cookie.

Frontend cannot manually read cookie.

So browser must send it automatically:

```ts
credentials: 'include'
```

### 74. What happens if CORS credentials are missing?

Cookie may not be sent or accepted.

Result:

```text
User appears unauthenticated even after login.
```

### 75. What is preflight request?

Browser sends OPTIONS request before some cross-origin requests.

Preflight checks:

- allowed origin
- allowed method
- allowed headers
- credentials support

## Express With MongoDB

### 76. How Express connects to MongoDB?

In this app, MongoDB connection happens in `server.js`, before listening:

```js
await connectDB(env.mongoUri, {
  serverSelectionTimeoutMs: env.mongoServerSelectionTimeoutMs,
  syncIndexes: env.syncIndexes
});
```

### 77. Why connect DB before app.listen?

If DB is required, server should not accept requests before DB is ready.

Otherwise, requests may fail unexpectedly.

### 78. How controllers use Mongoose?

Example:

```js
const account = await Account.findById(payload.sub);
```

Controllers and middleware use Mongoose models to read/write MongoDB.

## Express With Redis

### 79. How Express uses Redis in this app?

Express controllers call OTP service.

OTP service uses Redis for temporary OTP storage.

Flow:

```text
auth route -> authController -> otpService -> Redis
```

### 80. Should Redis logic be in route file?

Usually no.

Better:

```text
route -> controller -> service -> Redis/client
```

In this app:

```text
otpService.js handles Redis OTP logic
```

## Environment Variables

### 81. Why use env variables in Express app?

Use env variables for config:

- port
- MongoDB URI
- Redis URL
- JWT secret
- CORS origins
- rate limit config

In this app:

```text
backend/src/config/env.js
```

### 82. Why centralize env parsing?

Benefits:

- one place for defaults
- consistent type conversion
- cleaner app code
- easier maintenance

Example:

```js
port: toNumber(process.env.PORT, 5001)
```

## API Versioning and Structure

### 83. Why use /api prefix?

This app uses:

```text
/api/auth
/api/users
/api/teams
/api/skills
```

Benefits:

- separates API routes from frontend routes
- easier proxy setup
- clearer backend contract

### 84. What is API versioning?

API versioning allows changing APIs without breaking old clients.

Example:

```text
/api/v1/users
/api/v2/users
```

This app does not currently version APIs, but it can be added later.

## Pagination, Filtering, Sorting

### 85. How pagination works in Express API?

Client sends:

```text
GET /api/users?page=1&limit=5
```

Backend reads:

```js
req.query.page
req.query.limit
```

Then applies limit/skip in database query.

### 86. Why pagination is important?

Without pagination:

- response can be too large
- database query can be slow
- frontend table can become slow
- server memory usage increases

### 87. How filtering works?

Example:

```text
GET /api/users?status=active&role=admin
```

Backend builds query filter from `req.query`.

## Production Concerns

### 88. What is graceful shutdown?

Graceful shutdown closes server and connections before process exits.

In this app:

```js
process.on('SIGINT', () => shutdown('SIGINT'));
process.on('SIGTERM', () => shutdown('SIGTERM'));
```

Shutdown closes:

- HTTP server
- Redis
- MongoDB

### 89. Why not expose stack traces in production?

Stack traces reveal implementation details.

In this app:

```js
if (env.nodeEnv !== 'production') {
  response.stack = error.stack;
}
```

### 90. What is trust proxy?

`trust proxy` tells Express it is behind a reverse proxy.

Useful when deployed behind:

- Nginx
- load balancer
- Render/Railway/Heroku-style platforms

It affects:

- secure cookies
- client IP
- rate limiting
- protocol detection

Example:

```js
app.set('trust proxy', 1);
```

### 91. What is compression?

Compression reduces response size using gzip/brotli.

Express can use:

```js
import compression from 'compression';
app.use(compression());
```

This app does not currently use compression.

## Testing Express APIs

### 92. How to test Express APIs?

Common tools:

- Postman
- curl
- Supertest
- Jest/Vitest

Example curl:

```bash
curl -i http://localhost:5001/api/health
```

### 93. What should be tested?

Test:

- health endpoint
- signup/login
- protected routes
- role permissions
- validation errors
- pagination
- file upload validation
- error responses
- Redis fallback

## Common Negative Interview Questions

### 94. What happens if middleware does not call next?

If middleware does not send response and does not call `next()`, request hangs.

Bad:

```js
const middleware = (req, res, next) => {
  console.log('Missing next');
};
```

### 95. What happens if error handler is before routes?

It will not catch route errors correctly because routes are registered after it.

Error handler should be after routes.

### 96. What happens if express.json is missing?

`req.body` will be undefined for JSON requests.

Login/signup APIs may fail.

### 97. What happens if CORS origin is too open?

Risk increases, especially with credentialed cookies.

Do not allow every origin with credentials in production.

### 98. What happens if rate limiting is missing?

API is more vulnerable to:

- brute force
- OTP abuse
- scraping
- accidental overload

### 99. What happens if async errors are not handled?

Potential issues:

- unhandled promise rejection
- inconsistent error response
- request hangs
- server crash in some cases

### 100. What happens if large body limit is allowed?

Attackers can send huge payloads and consume memory.

Use reasonable limits:

```js
express.json({ limit: '1mb' })
```

### 101. What happens if uploaded files are served blindly?

Risks:

- malicious file access
- storage abuse
- wrong content type
- security issues

Validate uploads and restrict file types.

### 102. What happens if auth middleware trusts only frontend role?

Security issue.

Frontend role checks can be bypassed.

Backend must enforce role authorization.

In this app:

```js
.delete(requireRole('admin'), deleteUser)
```

### 103. How do you implement multer in mongodb?
Multer does not save files directly inside MongoDB. Instead, you use Multer to receive the file on your server, upload it to cloud storage (or your server disk), and then save the file's access URL as a text string inside MongoDB.

Here is the complete, industry-standard implementation using Node.js, Express, Multer, and Mongoose (MongoDB).

1. Install Dependencies<br/>
Run this command in your project terminal:

```js
npm install express mongoose multer
```

2. Define the MongoDB Schema<br/>
Create a schema that stores the file's metadata and its location URL.

```js
// models/File.js
const mongoose = require('mongoose');

const fileSchema = new mongoose.Schema({
  title: { type: String, required: true },
  fileUrl: { type: String, required: true }, // Stores the URL string, NOT the actual file
  mimeType: String,
  sizeInBytes: Number,
  createdAt: { type: Date, default: Date.now }
});

module.exports = mongoose.model('File', fileSchema);
```

3. Configure Multer and Express Routes<br/>
This setup uses Multer's diskStorage to save the file to a local uploads/ folder temporarily. It then saves that local path string directly into MongoDB.

```js
// server.js
const express = require('express');
const mongoose = require('mongoose');
const multer = require('multer');
const path = require('path');
const File = require('./models/File');

const app = express();
app.use(express.json());

// Connect to MongoDB
mongoose.connect('mongodb://localhost:27017/fileupload_db')
  .then(() => console.log('MongoDB Connected'))
  .catch(err => console.log(err));

// 1. Configure Multer Storage Engine
const storage = multer.diskStorage({
  destination: (req, file, cb) => {
    cb(null, 'uploads/'); // Make sure this folder exists in your project root
  },
  filename: (req, file, cb) => {
    // Rename file to prevent naming collisions (e.g., image-171829381.jpg)
    const uniqueSuffix = Date.now() + '-' + Math.round(Math.random() * 1E9);
    cb(null, file.fieldname + '-' + uniqueSuffix + path.extname(file.originalname));
  }
});

// 2. Add File Filters and Size Limits (Security Best Practice)
const upload = multer({ 
  storage: storage,
  limits: { fileSize: 5 * 1024 * 1024 }, // Limit: 5MB
  fileFilter: (req, file, cb) => {
    const allowedTypes = /jpeg|jpg|png|pdf/;
    const extName = allowedTypes.test(path.extname(file.originalname).toLowerCase());
    const mimeType = allowedTypes.test(file.mimetype);

    if (extName && mimeType) {
      return cb(null, true);
    } else {
      cb(new Error('Only .png, .jpg, .jpeg and .pdf files are allowed!'));
    }
  }
});

// 3. Serve the Uploads folder publicly so URLs work
app.use('/uploads', express.static(path.join(__dirname, 'uploads')));

// 4. The Upload Route
app.post('/api/upload', upload.single('myFile'), async (req, res) => {
  try {
    if (!req.file) {
      return res.status(400).json({ message: 'No file uploaded.' });
    }

    // Construct the accessible file URL
    const fileUrl = `${req.protocol}://${req.get('host')}/uploads/${req.file.filename}`;

    // Create a new database entry
    const newFile = new File({
      title: req.body.title || 'Untitled',
      fileUrl: fileUrl,
      mimeType: req.file.mimetype,
      sizeInBytes: req.file.size
    });

    await newFile.save();

    res.status(201).json({
      message: 'File uploaded and saved to MongoDB metadata successfully!',
      data: newFile
    });

  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// Error handling middleware for Multer limits/errors
app.use((err, req, res, next) => {
  if (err instanceof multer.MulterError) {
    return res.status(400).json({ message: `Multer Error: ${err.message}` });
  }
  if (err) {
    return res.status(400).json({ message: err.message });
  }
  next();
});

app.listen(3000, () => console.log('Server running on port 3000'));

```

Alternative: What if you must put files inside MongoDB?<br/>
If you are building a small project and strictly want the physical file inside the database, you have two alternative paths:

- Buffer Storage (Under 16MB): Change your Mongoose schema type to Buffer. Configure Multer to use multer.memoryStorage(). You can then save req.file.buffer directly to the document. Warning: This will slow down your database queries drastically.
- GridFS (Over 16MB): MongoDB has a built-in specification called GridFS for storing large files by splitting them into small chunks. To implement this with Multer, developers use a plugin called multer-gridfs-storage.

### 104. How do we implement helmet in express?
Helmet is a security middleware for Express that helps protect your app from common web vulnerabilities by automatically setting various HTTP response headers.

1. Install Helmet<br/>
Run the following command in your project terminal:

```js
  npm install helmet
```

2. Basic Implementation
Import and initialize Helmet at the very top of your Express application, right after creating the app instance. This ensures that headers are set for all subsequent routes and middleware.

```js
const express = require('express');
const helmet = require('helmet');

const app = express();

// Use Helmet early in your middleware stack
app.use(helmet());

app.get('/', (req, res) => {
  res.send('Secure application headers are active!');
});

app.listen(3000, () => console.log('Server running on port 3000'));
```

By adding that single app.use(helmet()) line, Helmet automatically configures 15 different security headers, including:
- X-Content-Type-Options: Prevents browsers from trying to guess ("sniff") the MIME type of a file.
- X-Frame-Options: Helps mitigate clickjacking attacks.
- Strict-Transport-Security (HSTS): Forces secure (HTTPS) connections to the server.
- X-XSS-Protection: Enables basic browser XSS filtering features.

3. Customizing Helmet Settings (Advanced)<br/>
By default, Helmet's Content Security Policy (CSP) middleware can be overly strict and might accidentally block external assets (like CDNs, Google Fonts, Bootstrap CSS, or external images/videos).

You can pass configuration objects to adjust or disable specific headers:
```js
app.use(
  helmet({
    // Customize Content Security Policy
    contentSecurityPolicy: {
      directives: {
        defaultSrc: ["'self'"],
        // Allow scripts from your own domain and trusted CDNs
        scriptSrc: ["'self'", "https://jsdelivr.net"],
        // Allow images from your own domain and Amazon S3
        imgSrc: ["'self'", "https://*.amazonaws.com", "data:"],
      },
    },
    // Example: Disable a header entirely if it conflicts with your reverse proxy
    xPoweredBy: false, 
  })
);
```

4. Common Issue with File Uploads (Cross-Origin Opener Policy) <br/>
If your app loads images or videos hosted on a different server (like AWS S3 or Cloudinary) and you notice they are failing to load after enabling Helmet, it is likely due to the Cross-Origin Resource Policy (CORP) header.

Fix it by adjusting your configuration like this:
```js
app.use(
  helmet({
    crossOriginResourcePolicy: { policy: "cross-origin" }
  })
);
```

### 105. What are the best strategy to implement the cors in express?
To implement CORS (Cross-Origin Resource Sharing) securely and effectively in Express, your best strategy is to avoid the wildcard (*) configuration in production and instead use the official cors middleware with dynamic origin validation, credential handling, and preflight caching.

1. Install the Middleware<br/>
Always use the official, well-maintained package rather than writing custom header middleware.

```js
npm install cors
```

2. The Best Strategy: Dynamic Origin Whitelisting
Instead of hardcoding a single domain or leaving your API wide open to the world, use a dynamic whitelist function. This allows you to support multiple environments (development, staging, production) safely.

```js
const express = require('express');
const cors = require('cors');

const app = express();

// 1. Define your allowed origins
const allowedOrigins = [
  'http://localhost:3000',      // Local React/Next.js frontend
  'https://yourdomain.com',     // Production frontend
  'https://yourdomain.com' // Staging frontend
];

// 2. Configure CORS options
const corsOptions = {
  origin: (origin, callback) => {
    // allow requests with no origin (like mobile apps, curl, or Postman)
    if (!origin) return callback(null, true);
    
    if (allowedOrigins.indexOf(origin) !== -1) {
      callback(null, true); // Origin allowed
    } else {
      callback(new Error('Blocked by CORS policy: Origin not allowed.'));
    }
  },
  methods: ['GET', 'POST', 'PUT', 'DELETE', 'PATCH'],
  allowedHeaders: ['Content-Type', 'Authorization'],
  credentials: true,          // Allows cookies and authorization headers
  maxAge: 86400               // 24 hours: Caches preflight OPTIONS requests
};

// 3. Apply the middleware globaly
app.use(cors(corsOptions));
```

3. Core Pillars of an Effective CORS Strategy<br/>
- Enable credentials: true carefully: If your frontend needs to send HTTP cookies, sessions, or Bearer tokens, this must be set to true. Crucial rule: If credentials is true, your origin cannot be a wildcard (*). It must be a specific domain.
- Leverage Preflight Caching (maxAge): Browsers automatically send an OPTIONS request before every POST, PUT, or DELETE to check permissions. This doubles your API traffic. Setting maxAge: 86400 forces the browser to cache that permission for 24 hours, heavily reducing server load.
- Restrict Specific Methods and Headers: Do not accept any random headers. Explicitly define your allowedHeaders (like Authorization and Content-Type) and methods to shrink your application's attack surface.

4. Advanced: Route-Specific CORS (Least Privilege)<br/>
If your app has public endpoints (like a public blog API) and highly secure endpoints (like user dashboards), don't apply the same relaxed CORS rules globally. Apply them selectively.

```js
// Public route - Accessible by any website
app.get('/api/public-posts', cors(), (req, res) => {
  res.json({ message: 'Anyone can see this!' });
});

// Secure route - Only accessible by your specific frontend setup
app.post('/api/secure-payment', cors(corsOptions), (req, res) => {
  res.json({ message: 'Only trusted origins can trigger this.' });
});
```

5. Interaction Checklist: Helmet + CORS<br/>
Since you are using Helmet, keep in mind that Helmet sets the Cross-Origin-Opener-Policy and Cross-Origin-Resource-Policy headers which can sometimes conflict with your CORS setup. If your frontend starts losing access to images or media served by Express after setting up CORS, modify your Helmet configuration to coexist smoothly:

```js
app.use(helmet({
  crossOriginResourcePolicy: { policy: "cross-origin" }
}));
app.use(cors(corsOptions)); // Place CORS right after Helmet
```

## App-Specific Express Interview Questions

### 106. Explain Express architecture of this app.

Answer:

```text
The app uses app.js to configure middleware and route modules. Each feature has its own route file and controller. Routes define URLs and middleware, controllers handle request logic, services handle reusable business logic like OTP, models handle MongoDB data, and errorHandler centralizes error responses.
```

### 107. Which global middleware does this app use?

This app uses:

- `helmet`
- `cors`
- `express-rate-limit`
- `express.json`
- `express.urlencoded`
- `cookie-parser`
- `express.static`
- `morgan`

### 108. How is authentication applied to user routes?

```js
userRoutes.use(requireAuth);
```

This protects every route registered after that line.

### 109. How is admin authorization applied?

```js
.delete(requireRole('admin'), deleteUser)
```

Only admin can delete users.

### 110. How is avatar upload handled?

```js
authRoutes.post(
  '/profile/avatar',
  requireAuth,
  uploadAvatar.single('avatar'),
  uploadProfileAvatar
);
```

This route:

1. authenticates user
2. parses uploaded file
3. stores avatar
4. updates profile avatar URL

### 111. How does Express handle 404 in this app?

Unknown route reaches:

```js
app.use(notFound);
```

Then `notFound` forwards a 404 error to `errorHandler`.

### 112. How does Express serve uploaded avatar?

```js
app.use('/uploads', express.static(uploadsDir));
```

Browser can access:

```text
/uploads/avatars/filename.jpeg
```

### 113. Why does this app use cookieParser?

Because auth JWT is stored in HTTP-only cookie.

`authMiddleware` reads:

```js
req.cookies?.[env.authCookieName]
```

### 114. Why does this app use cors credentials true?

Because frontend sends cookie-based auth requests.

Frontend:

```ts
credentials: 'include'
```

Backend:

```js
credentials: true
```

Both are needed for cookie auth across origins.

## Most Important Short Answers

### 115. Express in one line

```text
Express is a Node.js framework for building APIs using routes, middleware, and request/response helpers.
```

### 116. Middleware in one line

```text
Middleware is a function that runs in the request-response cycle and can modify req/res, end the response, or call next().
```

### 117. Router in one line

```text
Router lets us group related routes into modular route files.
```

### 118. Controller in one line

```text
Controller contains request handling logic for a route.
```

### 119. Error middleware in one line

```text
Error middleware has four parameters and centralizes error responses.
```

### 120. CORS in one line

```text
CORS controls which browser origins can access backend resources.
```

### 121. Helmet in one line

```text
Helmet sets security-related HTTP headers for Express apps.
```

### 122. Rate limiting in one line

```text
Rate limiting restricts request count in a time window to reduce abuse.
```

### 123. cookie-parser in one line

```text
cookie-parser reads Cookie headers and makes cookies available as req.cookies.
```

### 124. Multer in one line

```text
Multer is Express middleware for handling multipart/form-data file uploads.
```

## Final Express Interview Checklist

Must know:

- Express app setup
- `app.use`
- middleware
- `next`
- error middleware
- router
- route params
- query params
- request body
- response methods
- REST methods
- status codes
- controllers
- service layer
- async error handling
- CORS
- Helmet
- rate limiting
- cookies
- auth middleware
- role middleware
- static files
- file uploads
- environment variables
- graceful shutdown
- 404 handling
- production security concerns

Strong answer pattern:

```text
Definition -> Example -> Why it matters -> App usage
```

Example:

```text
Middleware is a function that runs during the request-response cycle. For example, requireAuth verifies JWT before protected routes. It matters because it centralizes cross-cutting concerns. In our app, userRoutes.use(requireAuth) protects all user APIs.
```


================================================================
*********************** Deep Drive *****************************
================================================================

### 125. What is rate limiting in api express js?
Rate limiting in a Node.js API protects your server from performance degradation, DDoS attacks, brute-force security threats, and high cloud resource bills. It restricts how many requests a user, IP address, or token can make to your backend within a given time frame.

Standard Implementation (Express)
For most standard setups, you should use the express-rate-limit npm package. It handles header standards automatically and integrates smoothly into Express routes.

1. Install the Package
npm install express-rate-limit

2. Apply a Global Limiter
This configuration restricts every unique IP to a maximum of 100 requests every 15 minutes:

import { rateLimit } from 'express-rate-limit';

const globalLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 min
  limit: 100, // Limit each IP to 100 requests per window
  standardHeaders: 'draft-8',
  legacyHeaders: false,
});

app.use(globalLimiter);


3. Set Up Route-Specific Overrides
Use tighter restrictions for high-risk endpoints, such as auth routes, to prevent abuse.
const authLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  limit: 5, // 5 attempts max
  message: 'Too many attempts, try again later.'
});

app.post('/api/login', authLimiter, (req, res) => { /* ... */ });


Scaling to Production with Redis
By default, express-rate-limit saves data in local memory. In a multi-instance (cluster) environment behind a load balancer, this prevents global limits from working properly. Use a Redis store to centralize tracking.

Install: npm install rate-limit-redis redis

Configure: Utilize rate-limit-redis to connect to your central Redis cache.

Architectural Rules for Production
- Design for Fail-Open: Ensure traffic continues if Redis fails.
- Use Unique Identifiers: Track users via API keys or JWT claims (req.user.id) rather than just req.ip for more accurate throttling.- Offload to Gateways: For high traffic, consider using NGINX, Kong, or AWS API Gateway to handle limits before they reach your application.

