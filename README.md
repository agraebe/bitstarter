# Bitstarter Project

A Node.js application that combines an HTML/CSS validation tool with a Bootstrap-based landing page. This project teaches command-line application development, DOM parsing, and basic web development.

## Overview

The Bitstarter project consists of three main components:

1. **HTML Grader Tool** (`grader.js`) - A command-line utility for validating HTML structure
2. **Web Server** (`web.js`) - An Express.js server for serving the landing page
3. **Landing Page** (`index.html`) - A Bootstrap-based responsive webpage

## Quick Start

### Prerequisites

- Node.js 0.8.x
- npm 1.1.x

### Installation

```bash
npm install
```

### Running the Web Server

```bash
node web.js
```

The server will start on port 5000 (or the PORT environment variable if set).

### Using the HTML Grader

```bash
# Grade a local HTML file
node grader.js -f index.html -c checks.json

# Grade a remote HTML file
node grader.js -u http://example.com -c checks.json
```

## Project Structure

```
├── grader.js          # HTML validation command-line tool
├── web.js             # Express.js web server
├── index.html         # Bootstrap landing page
├── checks.json        # HTML element validation rules
├── package.json       # Node.js dependencies
├── Procfile          # Heroku deployment configuration
└── test/             # Test files and configurations
    ├── grader.js     # Test version of grader
    ├── test1.html    # Test HTML file 1
    ├── test2.html    # Test HTML file 2
    ├── checks-test-1.json  # Test validation rules 1
    └── checks-test-2.json  # Test validation rules 2
```

## Dependencies

- **express** (2.5.x) - Web application framework
- **cheerio** - Server-side jQuery implementation for HTML parsing
- **commander** - Command-line interface framework
- **request** - HTTP client for fetching remote URLs

## Features

- **HTML Validation**: Check HTML files for required elements and CSS classes
- **Remote URL Support**: Validate HTML content from remote URLs
- **Configurable Rules**: Define validation rules via JSON configuration
- **Web Interface**: Serve HTML content via Express.js server
- **Bootstrap Integration**: Responsive design with Bootstrap CSS framework

## Documentation

For detailed API documentation, see:
- [Grader API Documentation](./docs/GRADER_API.md)
- [Web Server API Documentation](./docs/WEB_SERVER_API.md)
- [HTML Components Documentation](./docs/HTML_COMPONENTS.md)
- [Configuration Guide](./docs/CONFIGURATION.md)

## License

This project is for educational purposes.