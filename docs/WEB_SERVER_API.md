# Web Server API Documentation

The `web.js` module provides a simple Express.js web server for serving the Bitstarter landing page.

## Overview

The web server is a minimal Express.js application that serves static HTML content. It's designed for hosting the Bitstarter landing page with a single route handler.

## Server Configuration

### Dependencies
- **express** (2.5.x): Web application framework
- **fs**: File system operations (Node.js built-in)

### Environment Variables
- `PORT`: Server port (default: 5000)

## API Endpoints

### GET /

Serves the main landing page.

**URL**: `/`  
**Method**: `GET`  
**Auth Required**: No  
**Parameters**: None  

**Success Response:**
- **Code**: 200 OK
- **Content-Type**: `text/html`
- **Content**: Contents of `index.html`

**Example Request:**
```bash
curl http://localhost:5000/
```

**Example Response:**
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="uft-8">
    <title>My First Bitstarter</title>
    <!-- ... rest of index.html content ... -->
  </head>
  <!-- ... -->
</html>
```

## Server Implementation

### Code Structure

```javascript
var express = require('express');
var fs = require('fs');

var app = express.createServer(express.logger());

app.get('/', function(request, response) {
    var buf = new Buffer(fs.readFileSync('index.html'), "utf-8");
    response.send(buf.toString());
});

var port = process.env.PORT || 5000;

app.listen(port, function() {
  console.log("Listening on " + port);
});
```

### Key Components

#### Express Application
- **Framework**: Express.js 2.5.x
- **Middleware**: Express logger for request logging
- **File Serving**: Synchronous file reading with Buffer conversion

#### Route Handler
- **Path**: `/` (root)
- **Method**: GET
- **Handler**: Reads `index.html` and sends as response
- **Encoding**: UTF-8

#### Server Startup
- **Port Resolution**: Environment variable `PORT` or default 5000
- **Startup Message**: Logs listening port to console

## Usage Examples

### Starting the Server

```bash
# Start with default port (5000)
node web.js

# Start with custom port
PORT=3000 node web.js

# Start with environment file
export PORT=8080
node web.js
```

### Server Output
```
Listening on 5000
```

### Accessing the Application

```bash
# Local access
curl http://localhost:5000/

# Check if server is running
wget -qO- http://localhost:5000/ | head -1
```

## Deployment

### Heroku Deployment

The server is configured for Heroku deployment:

1. **Procfile**: Defines the web process
   ```
   web: node web.js
   ```

2. **Port Binding**: Uses `process.env.PORT` for dynamic port assignment

3. **Dependencies**: Defined in `package.json`

### Local Development

```bash
# Install dependencies
npm install

# Start development server
node web.js

# Server will be available at http://localhost:5000
```

### Production Considerations

1. **Static File Serving**: Current implementation reads file on each request
   - Consider caching for production
   - Use express.static() for better performance

2. **Error Handling**: No error handling for missing files
   - Add try/catch for file operations
   - Implement 404 error pages

3. **Security**: No security middleware
   - Consider adding helmet.js
   - Implement HTTPS in production

## Monitoring and Logging

### Request Logging
The server uses Express's built-in logger middleware:
```javascript
express.logger()
```

This logs all HTTP requests in Common Log Format:
```
127.0.0.1 - - [10/Oct/2023:13:55:36 +0000] "GET / HTTP/1.1" 200 2048
```

### Custom Logging Example
```javascript
app.use(function(req, res, next) {
    console.log(`${new Date().toISOString()} - ${req.method} ${req.url}`);
    next();
});
```

## Extending the Server

### Adding Routes
```javascript
// Add API endpoint
app.get('/api/status', function(req, res) {
    res.json({ status: 'ok', timestamp: Date.now() });
});

// Add static file serving
app.use('/static', express.static('public'));
```

### Error Handling
```javascript
// 404 handler
app.use(function(req, res) {
    res.status(404).send('Page not found');
});

// Error handler
app.use(function(err, req, res, next) {
    console.error(err.stack);
    res.status(500).send('Internal Server Error');
});
```

### Middleware Integration
```javascript
// Body parsing
app.use(express.bodyParser());

// Session management
app.use(express.cookieParser());
app.use(express.session({ secret: 'your-secret' }));
```

## Performance Optimization

### File Caching
```javascript
var htmlContent;

// Cache file content on startup
fs.readFile('index.html', 'utf8', function(err, data) {
    if (err) throw err;
    htmlContent = data;
});

app.get('/', function(req, res) {
    res.send(htmlContent);
});
```

### Compression
```javascript
app.use(express.compress());
```

## Testing the Server

### Unit Tests
```javascript
const request = require('supertest');
const app = require('./web');

describe('GET /', function() {
    it('responds with html', function(done) {
        request(app)
            .get('/')
            .expect('Content-Type', /html/)
            .expect(200, done);
    });
});
```

### Load Testing
```bash
# Using Apache Bench
ab -n 1000 -c 10 http://localhost:5000/

# Using curl for basic check
curl -w "%{http_code}" http://localhost:5000/
```