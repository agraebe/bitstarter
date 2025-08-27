# Complete API Reference

This document provides a comprehensive reference for all APIs, functions, and components in the Bitstarter project.

## Table of Contents

1. [Command Line Interface](#command-line-interface)
2. [Programmatic APIs](#programmatic-apis)
3. [Web Server Endpoints](#web-server-endpoints)
4. [HTML Components](#html-components)
5. [Configuration](#configuration)
6. [Usage Examples](#usage-examples)
7. [Integration Patterns](#integration-patterns)

## Command Line Interface

### HTML Grader Tool

The primary command-line interface for HTML validation.

#### Basic Usage
```bash
node grader.js [options]
```

#### Options Reference
| Flag | Long Form | Argument | Default | Description |
|------|-----------|----------|---------|-------------|
| `-c` | `--checks` | `<file>` | `checks.json` | Path to validation rules file |
| `-f` | `--file` | `<file>` | `index.html` | Path to HTML file to validate |
| `-u` | `--url` | `<url>` | None | URL of HTML content to validate |

#### Examples
```bash
# Basic validation with defaults
node grader.js

# Custom files
node grader.js -f custom.html -c custom-checks.json

# Remote validation
node grader.js -u https://example.com -c checks.json

# Complex validation
node grader.js --file dist/index.html --checks production-checks.json
```

#### Output Format
```json
{
    "h1": true,
    ".navigation": true,
    ".logo": false,
    ".footer": true
}
```

### Web Server

#### Starting the Server
```bash
# Default port (5000)
node web.js

# Custom port
PORT=3000 node web.js

# Production mode
NODE_ENV=production PORT=80 node web.js
```

## Programmatic APIs

### Grader Module (`grader.js`)

#### Exported Functions

##### `checkHtmlFile(htmlfile, checksfile)`

Validates an HTML file against validation rules.

**Signature:**
```javascript
function checkHtmlFile(htmlfile: string, checksfile: string): Object
```

**Parameters:**
- `htmlfile` (string): Path to HTML file
- `checksfile` (string): Path to JSON validation rules

**Returns:**
- Object mapping selectors to boolean validation results

**Example:**
```javascript
const grader = require('./grader');
const results = grader.checkHtmlFile('index.html', 'checks.json');

// Process results
Object.entries(results).forEach(([selector, found]) => {
    console.log(`${selector}: ${found ? 'PASS' : 'FAIL'}`);
});
```

**Error Handling:**
```javascript
try {
    const results = grader.checkHtmlFile('nonexistent.html', 'checks.json');
} catch (error) {
    console.error('Validation failed:', error.message);
}
```

#### Internal Functions

##### `assertFileExists(infile)`

**Signature:**
```javascript
function assertFileExists(infile: string): string
```

**Purpose:** File existence validation  
**Throws:** Process exit if file doesn't exist  

##### `cheerioHtmlFile(htmlfile)`

**Signature:**
```javascript
function cheerioHtmlFile(htmlfile: string): CheerioStatic
```

**Purpose:** Load HTML file into Cheerio DOM  
**Returns:** Cheerio object for DOM manipulation  

##### `loadChecks(checksfile)`

**Signature:**
```javascript
function loadChecks(checksfile: string): string[]
```

**Purpose:** Parse JSON validation rules  
**Returns:** Array of CSS selectors  

##### `getURL(url, checksfile)`

**Signature:**
```javascript
function getURL(url: string, checksfile: string): void
```

**Purpose:** Fetch and validate remote HTML  
**Side Effects:** Prints results to console  

## Web Server Endpoints

### Express.js API

#### Base Configuration
- **Framework:** Express.js 2.5.x
- **Port:** `process.env.PORT || 5000`
- **Middleware:** Express logger

#### Endpoints

##### `GET /`

Serves the main landing page.

**Request:**
```http
GET / HTTP/1.1
Host: localhost:5000
```

**Response:**
```http
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8

<!DOCTYPE html>
<html lang="en">
...
</html>
```

**cURL Example:**
```bash
curl -i http://localhost:5000/
```

**JavaScript Example:**
```javascript
fetch('http://localhost:5000/')
    .then(response => response.text())
    .then(html => console.log(html));
```

#### Server Events

##### Startup Event
```javascript
app.listen(port, function() {
    console.log("Listening on " + port);
});
```

##### Request Logging
All requests are logged via Express middleware:
```
127.0.0.1 - - [timestamp] "GET / HTTP/1.1" 200 2048
```

## HTML Components

### Document Structure

#### Page Layout
```html
<div class="container">
    <div class="row navigation">...</div>
    <div class="row heading">...</div>
    <div class="row subheading">...</div>
    <div class="row pitch">...</div>
    <div class="row section1">...</div>
    <div class="row section2">...</div>
    <div class="row faq">...</div>
    <div class="row footer">...</div>
</div>
```

#### Component Reference

| Component | CSS Class | Grid | Purpose |
|-----------|-----------|------|---------|
| Navigation | `.navigation` | 2+6+4 | Top navigation bar |
| Heading | `.heading` | 12 | Main page title |
| Subheading | `.subheading` | 12 | Page description |
| Pitch | `.pitch` | 6+6 | Value proposition |
| Marketing | `.section1`, `.section2` | 12 | Feature sections |
| FAQ | `.faq` | 12 | Questions section |
| Footer | `.footer` | 12 | Site footer |

#### Navigation Components
```html
<div class="row navigation">
    <div class="span2 logo">Logo</div>
    <div class="span6 blank">Navigation</div>
    <div class="span4 about">About</div>
</div>
```

#### Interactive Components
```html
<div class="span6">
    <div class="thermometer">Progress Indicator</div>
    <div class="order">Call to Action</div>
    <div class="social">Social Links</div>
</div>
```

### CSS Classes

#### Layout Classes
- `.container` - Main wrapper (960px width)
- `.row` - Bootstrap row with debug border
- `.span*` - Bootstrap grid columns

#### Component Classes
- `.navigation`, `.pitch`, `.section1`, `.section2`, `.faq`, `.footer` - Section padding
- `.video`, `.thermometer`, `.order`, `.social` - Interactive components
- `.lead` - Typography styling

## Configuration

### Package Configuration (`package.json`)

```javascript
{
    name: "node-example",
    version: "0.0.1",
    dependencies: {
        express: "2.5.x"
    },
    engines: {
        node: "0.8.x",
        npm: "1.1.x"
    }
}
```

### Validation Rules (`checks.json`)

```javascript
[
    "h1",                // Required heading
    ".navigation",       // Navigation section
    ".logo",            // Logo component
    ".pitch",           // Value proposition
    ".footer"           // Footer section
]
```

### Deployment Configuration (`Procfile`)

```
web: node web.js
```

## Usage Examples

### Basic Website Validation

```javascript
// validate-site.js
const grader = require('./grader');

function validateSite(htmlFile) {
    const results = grader.checkHtmlFile(htmlFile, 'checks.json');
    
    const passed = Object.values(results).every(Boolean);
    const passedCount = Object.values(results).filter(Boolean).length;
    const totalCount = Object.keys(results).length;
    
    console.log(`Validation Results: ${passedCount}/${totalCount} checks passed`);
    
    if (!passed) {
        const failed = Object.entries(results)
            .filter(([_, found]) => !found)
            .map(([selector, _]) => selector);
        
        console.log('Failed checks:', failed.join(', '));
    }
    
    return passed;
}

// Usage
validateSite('index.html');
```

### Batch HTML Validation

```javascript
// batch-validate.js
const fs = require('fs');
const path = require('path');
const grader = require('./grader');

function validateDirectory(dir) {
    const files = fs.readdirSync(dir)
        .filter(file => file.endsWith('.html'))
        .map(file => path.join(dir, file));
    
    const results = {};
    
    files.forEach(file => {
        try {
            const validation = grader.checkHtmlFile(file, 'checks.json');
            const passed = Object.values(validation).every(Boolean);
            results[file] = { passed, details: validation };
        } catch (error) {
            results[file] = { passed: false, error: error.message };
        }
    });
    
    return results;
}

// Usage
const results = validateDirectory('./pages');
console.log(JSON.stringify(results, null, 2));
```

### Custom Web Server

```javascript
// custom-server.js
const express = require('express');
const grader = require('./grader');

const app = express();

// Serve static files
app.use('/static', express.static('public'));

// Main page
app.get('/', (req, res) => {
    res.sendFile(__dirname + '/index.html');
});

// API endpoint for validation
app.get('/api/validate', (req, res) => {
    const { file, checks } = req.query;
    
    try {
        const results = grader.checkHtmlFile(
            file || 'index.html',
            checks || 'checks.json'
        );
        
        res.json({
            success: true,
            results: results,
            summary: {
                total: Object.keys(results).length,
                passed: Object.values(results).filter(Boolean).length
            }
        });
    } catch (error) {
        res.status(500).json({
            success: false,
            error: error.message
        });
    }
});

app.listen(5000, () => {
    console.log('Custom server running on port 5000');
});
```

## Integration Patterns

### CI/CD Integration

#### GitHub Actions Workflow
```yaml
name: HTML Validation
on: [push, pull_request]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-node@v2
        with:
          node-version: '0.8'
      - run: npm install
      - run: node grader.js -f index.html -c checks.json
```

#### NPM Scripts
```json
{
  "scripts": {
    "validate": "node grader.js",
    "validate:all": "find . -name '*.html' -exec node grader.js -f {} \\;",
    "server": "node web.js",
    "dev": "nodemon web.js"
  }
}
```

### Testing Integration

#### Mocha Test Suite
```javascript
// test/validation.test.js
const assert = require('assert');
const grader = require('../grader');

describe('HTML Validation', () => {
    it('should validate index.html successfully', () => {
        const results = grader.checkHtmlFile('index.html', 'checks.json');
        const allPassed = Object.values(results).every(Boolean);
        assert.ok(allPassed, 'All validation checks should pass');
    });
    
    it('should detect missing elements', () => {
        const results = grader.checkHtmlFile('test/incomplete.html', 'checks.json');
        assert.ok(!results['.missing-element'], 'Should detect missing elements');
    });
});
```

### Monitoring Integration

#### Health Check Endpoint
```javascript
// Add to web.js
app.get('/health', (req, res) => {
    try {
        const validation = grader.checkHtmlFile('index.html', 'checks.json');
        const healthy = Object.values(validation).every(Boolean);
        
        res.status(healthy ? 200 : 503).json({
            status: healthy ? 'healthy' : 'degraded',
            validation: validation,
            timestamp: new Date().toISOString()
        });
    } catch (error) {
        res.status(500).json({
            status: 'error',
            error: error.message
        });
    }
});
```

## Error Handling

### Common Errors

| Error | Cause | Solution |
|-------|-------|----------|
| File not found | Missing HTML/checks file | Verify file paths |
| JSON parse error | Invalid checks.json | Validate JSON syntax |
| Network timeout | Remote URL unreachable | Check URL and connectivity |
| Permission denied | File access restrictions | Check file permissions |

### Error Handling Patterns

```javascript
// Robust validation with error handling
function safeValidate(htmlFile, checksFile) {
    try {
        // Check if files exist
        if (!fs.existsSync(htmlFile)) {
            throw new Error(`HTML file not found: ${htmlFile}`);
        }
        
        if (!fs.existsSync(checksFile)) {
            throw new Error(`Checks file not found: ${checksFile}`);
        }
        
        // Perform validation
        const results = grader.checkHtmlFile(htmlFile, checksFile);
        
        return {
            success: true,
            results: results
        };
        
    } catch (error) {
        return {
            success: false,
            error: error.message,
            code: error.code || 'VALIDATION_ERROR'
        };
    }
}
```

This completes the comprehensive API documentation for the Bitstarter project. All public APIs, functions, and components are now fully documented with examples and usage instructions.