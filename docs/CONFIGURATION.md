# Configuration Documentation

This document describes all configuration files used in the Bitstarter project and their usage.

## Overview

The project uses several configuration files to manage dependencies, validation rules, and deployment settings:

- `package.json` - Node.js project configuration and dependencies
- `checks.json` - HTML validation rules for the grader tool
- `Procfile` - Heroku deployment configuration

## package.json

Node.js project configuration file that defines the project metadata, dependencies, and runtime requirements.

### Structure

```json
{
  "name": "node-example",
  "version": "0.0.1",
  "dependencies": {
    "express": "2.5.x"
  },
  "engines": {
    "node": "0.8.x",
    "npm": "1.1.x"
  }
}
```

### Fields

#### Project Metadata
| Field | Value | Description |
|-------|-------|-------------|
| `name` | `"node-example"` | Project identifier for npm |
| `version` | `"0.0.1"` | Semantic version number |

#### Dependencies
| Package | Version | Purpose |
|---------|---------|---------|
| `express` | `2.5.x` | Web application framework |

**Note**: Additional dependencies are installed but not listed in package.json:
- `cheerio` - Server-side jQuery for HTML parsing
- `commander` - Command-line interface framework
- `request` - HTTP client library

#### Engine Requirements
| Engine | Version | Requirement |
|--------|---------|-------------|
| `node` | `0.8.x` | Node.js runtime version |
| `npm` | `1.1.x` | npm package manager version |

### Usage

#### Installation
```bash
# Install all dependencies
npm install

# Install specific package
npm install express@2.5.x
```

#### Version Management
```bash
# Check current versions
node --version
npm --version

# Verify compatibility
npm list
```

### Updating Dependencies

#### Adding New Dependencies
```json
{
  "dependencies": {
    "express": "2.5.x",
    "body-parser": "^1.0.0",
    "morgan": "^1.0.0"
  }
}
```

#### Development Dependencies
```json
{
  "devDependencies": {
    "mocha": "^2.0.0",
    "supertest": "^1.0.0"
  }
}
```

#### Scripts Section
```json
{
  "scripts": {
    "start": "node web.js",
    "test": "mocha test/",
    "dev": "nodemon web.js"
  }
}
```

## checks.json

Configuration file that defines HTML validation rules for the grader tool. Contains an array of CSS selectors that must be present in HTML files.

### Structure

```json
[
  "h1",
  ".navigation",
  ".logo",
  ".blank",
  ".about",
  ".heading",
  ".subheading",
  ".pitch",
  ".video",
  ".thermometer",
  ".order",
  ".social",
  ".section1",
  ".section2",
  ".faq",
  ".footer"
]
```

### Validation Rules

#### Element Selectors
| Selector | Purpose | Required Element |
|----------|---------|------------------|
| `"h1"` | Page title | Main heading element |

#### Class Selectors
| Selector | Purpose | Expected Content |
|----------|---------|------------------|
| `".navigation"` | Top navigation bar | Site navigation |
| `".logo"` | Brand area | Company logo |
| `".blank"` | Spacer/content area | Navigation content |
| `".about"` | About section | Company info |
| `".heading"` | Page heading section | Main title |
| `".subheading"` | Subtitle section | Page description |
| `".pitch"` | Value proposition | Main selling point |
| `".video"` | Video content area | Product demo |
| `".thermometer"` | Progress indicator | Funding progress |
| `".order"` | Call-to-action | Purchase button |
| `".social"` | Social media links | Social sharing |
| `".section1"` | Marketing section 1 | Feature details |
| `".section2"` | Marketing section 2 | Additional features |
| `".faq"` | FAQ section | Questions/answers |
| `".footer"` | Site footer | Contact info |

### Usage

#### Basic Validation
```bash
# Use default checks.json
node grader.js -f index.html

# Specify custom checks file
node grader.js -f mypage.html -c custom-checks.json
```

#### Creating Custom Checks

**Minimal Checks**:
```json
[
  "h1",
  ".container",
  ".footer"
]
```

**Bootstrap-Specific Checks**:
```json
[
  ".container",
  ".row",
  ".span12",
  ".btn",
  ".nav"
]
```

**SEO-Focused Checks**:
```json
[
  "title",
  "meta[name='description']",
  "h1",
  "h2",
  ".breadcrumb"
]
```

#### Advanced Selectors

**Attribute Selectors**:
```json
[
  "input[type='email']",
  "img[alt]",
  "a[href^='mailto:']"
]
```

**Pseudo-class Selectors**:
```json
[
  "nav ul li:first-child",
  "form input:required"
]
```

**Complex Selectors**:
```json
[
  "div.container > .row",
  ".navbar .nav > li > a"
]
```

### Validation Results

#### Success Output
```json
{
    "h1": true,
    ".navigation": true,
    ".logo": true,
    ".footer": true
}
```

#### Failure Output
```json
{
    "h1": true,
    ".navigation": false,
    ".logo": true,
    ".footer": false
}
```

## Procfile

Heroku deployment configuration file that specifies the commands to run for different process types.

### Structure

```
web: node web.js
```

### Process Types

#### Web Process
- **Command**: `node web.js`
- **Purpose**: Start the web server
- **Port Binding**: Uses `process.env.PORT`

### Usage

#### Local Development
```bash
# Install Heroku CLI
npm install -g heroku

# Start local server (simulates Heroku)
heroku local web
```

#### Heroku Deployment
```bash
# Create Heroku app
heroku create your-app-name

# Deploy to Heroku
git push heroku main

# Scale web process
heroku ps:scale web=1
```

### Advanced Procfile Configurations

#### Multiple Process Types
```
web: node web.js
worker: node worker.js
cron: node scheduled-task.js
```

#### Environment-Specific Commands
```
web: NODE_ENV=production node web.js
release: node migrate.js
```

#### Process Management
```bash
# View running processes
heroku ps

# Restart all processes
heroku restart

# View logs
heroku logs --tail
```

## Environment Variables

### Required Variables
| Variable | Default | Purpose |
|----------|---------|---------|
| `PORT` | `5000` | Web server port |

### Optional Variables
| Variable | Purpose | Example |
|----------|---------|---------|
| `NODE_ENV` | Environment mode | `production` |
| `LOG_LEVEL` | Logging verbosity | `debug` |

### Setting Environment Variables

#### Local Development
```bash
# Command line
PORT=3000 node web.js

# Environment file (.env)
PORT=3000
NODE_ENV=development
```

#### Heroku Deployment
```bash
# Set config variables
heroku config:set PORT=5000
heroku config:set NODE_ENV=production

# View config
heroku config
```

## Configuration Best Practices

### Security
1. **Never commit secrets** to version control
2. **Use environment variables** for sensitive data
3. **Validate configuration** on startup

### Maintainability
1. **Document all configuration** options
2. **Use semantic versioning** for dependencies
3. **Keep configurations minimal** and focused

### Deployment
1. **Test configurations** in staging environment
2. **Use configuration management** tools
3. **Monitor configuration changes**

### Example: Secure Configuration

#### .env.example
```
# Copy to .env and fill in values
PORT=5000
NODE_ENV=development
DATABASE_URL=postgres://user:pass@localhost/db
SECRET_KEY=your-secret-key-here
```

#### Configuration Validation
```javascript
// config.js
const requiredEnvVars = ['PORT', 'DATABASE_URL'];

requiredEnvVars.forEach(envVar => {
    if (!process.env[envVar]) {
        console.error(`Missing required environment variable: ${envVar}`);
        process.exit(1);
    }
});

module.exports = {
    port: process.env.PORT || 5000,
    database: process.env.DATABASE_URL,
    environment: process.env.NODE_ENV || 'development'
};
```