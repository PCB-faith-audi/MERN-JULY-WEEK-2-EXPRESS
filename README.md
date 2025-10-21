# Express.js — Comprehensive Guide

## Overview
Express.js is a fast, unopinionated, minimalist web framework for Node.js. It's widely used to build APIs and web applications due to its simplicity, middleware model, routing, and strong ecosystem.

This README provides a practical reference: installation, core concepts, recommended patterns, examples, testing, deployment, and resources.

---

## Table of Contents
- Installation
- Quick Start
- Project Structure (recommended)
- Core Concepts
  - Middleware
  - Routing
  - Error handling
  - Serving static files
  - Request body parsing
- Security & best practices
- Performance tips
- Testing
- Deployment
- Example: RESTful Students API
- Further reading

---

## Installation
Requirements:
- Node.js >= 14 (LTS recommended)
- npm or yarn

Create a new project and install Express:
```bash
mkdir my-express-app
cd my-express-app
npm init -y
npm install express
# optional dev tools
npm install --save-dev nodemon
```

Add basic start scripts in package.json:
```json
"scripts": {
  "start": "node index.js",
  "dev": "nodemon index.js"
}
```

---

## Quick Start
Create `index.js`:
```js
const express = require('express');
const app = express();

app.use(express.json()); // parse JSON bodies

app.get('/', (req, res) => {
  res.send('Hello Express');
});

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => console.log(`Server listening on ${PORT}`));
```

Run:
```bash
npm run dev
```

---

## Recommended Project Structure
A minimal, scalable layout:
```
/src
  /config       # database, env-loading
  /routes       # route definitions
  /controllers  # handlers
  /models       # DB models (Mongoose/Sequelize/etc.)
  /middleware   # custom middleware
  index.js      # app bootstrap
.env
package.json
```

---

## Core Concepts

### Middleware
Middleware functions have access to req, res, next. Use them for logging, auth, parsing, validation.
```js
app.use((req, res, next) => {
  console.log(`${req.method} ${req.url}`);
  next();
});
```

### Routing
Keep route definitions concise and delegate logic to controllers.
```js
// routes/users.js
const express = require('express');
const router = express.Router();
router.get('/', listUsers);
router.post('/', createUser);
module.exports = router;
```

### Error Handling
Centralize error handling:
```js
app.use((err, req, res, next) => {
  console.error(err);
  res.status(err.status || 500).json({ error: err.message || 'Internal Server Error' });
});
```

### Serving Static Files
```js
app.use('/static', express.static('public'));
```

### Request Body Parsing
Use built-in parsers:
```js
app.use(express.json());
app.use(express.urlencoded({ extended: false }));
```

---

## Security & Best Practices
- Never commit `.env` to git (add to .gitignore).
- Use helmet for security headers: `npm install helmet` and `app.use(require('helmet')())`.
- Validate and sanitize inputs (Joi, express-validator).
- Limit request size: `express.json({ limit: '10kb' })`.
- Implement rate limiting (express-rate-limit) and CORS configuration.
- Store secrets in environment variables and use process managers (PM2) or container secrets in production.

---

## Performance Tips
- Use compression: `npm install compression` and `app.use(require('compression')())`.
- Use a reverse proxy (NGINX) for TLS termination and static file caching.
- Cache responses where appropriate (Redis).
- Keep middleware order optimized; place lightweight middleware earlier.

---

## Testing
- Unit-test controllers and middleware with Jest or Mocha/Chai.
- For integration tests, use Supertest to make requests against an app instance.
Example:
```js
const request = require('supertest');
const app = require('../src/index'); // express app
test('GET / responds', async () => {
  const res = await request(app).get('/');
  expect(res.statusCode).toBe(200);
});
```

---

## Deployment
Common options:
- Containerize with Docker and run on Kubernetes or a cloud service.
- Use Heroku, Vercel (serverless functions), AWS Elastic Beanstalk, or DigitalOcean App Platform.