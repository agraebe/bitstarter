# Grader API Documentation

The `grader.js` module provides HTML validation functionality through both a command-line interface and programmatic API.

## Overview

The HTML grader validates HTML files against a set of predefined CSS selectors to ensure required elements are present. It supports both local files and remote URLs.

## Command Line Interface

### Usage

```bash
node grader.js [options]
```

### Options

| Option | Description | Default | Required |
|--------|-------------|---------|----------|
| `-c, --checks <file>` | Path to checks JSON file | `checks.json` | No |
| `-f, --file <file>` | Path to HTML file to validate | `index.html` | No* |
| `-u, --url <url>` | URL to HTML file to validate | None | No* |

*Either `--file` or `--url` must be specified, but not both.

### Examples

#### Validate Local File
```bash
# Use default files
node grader.js

# Specify custom files
node grader.js -f mypage.html -c mychecks.json
```

#### Validate Remote URL
```bash
# Validate a remote webpage
node grader.js -u http://example.com -c checks.json

# Validate with custom checks
node grader.js -u https://mysite.com/page.html -c custom-checks.json
```

### Output Format

The grader outputs JSON with validation results:

```json
{
    "h1": true,
    ".navigation": true,
    ".logo": false,
    ".about": true
}
```

- `true`: Element/selector found in HTML
- `false`: Element/selector not found in HTML

## Programmatic API

### Exported Functions

#### `checkHtmlFile(htmlfile, checksfile)`

Validates an HTML file against a checks configuration file.

**Parameters:**
- `htmlfile` (string): Path to the HTML file to validate
- `checksfile` (string): Path to the JSON file containing validation rules

**Returns:**
- Object with validation results (selector → boolean mapping)

**Example:**
```javascript
const grader = require('./grader');

const results = grader.checkHtmlFile('index.html', 'checks.json');
console.log(results);
// Output: { "h1": true, ".navigation": true, ... }
```

### Internal Functions

#### `assertFileExists(infile)`

Validates that a file exists and returns the filename as a string.

**Parameters:**
- `infile` (string): File path to check

**Returns:**
- String representation of the file path

**Throws:**
- Exits process with code 1 if file doesn't exist

**Example:**
```javascript
const filename = assertFileExists('index.html');
// Returns: 'index.html' (if file exists)
```

#### `cheerioHtmlFile(htmlfile)`

Loads an HTML file using Cheerio for DOM manipulation.

**Parameters:**
- `htmlfile` (string): Path to HTML file

**Returns:**
- Cheerio object for DOM manipulation

**Example:**
```javascript
const $ = cheerioHtmlFile('index.html');
const title = $('title').text();
```

#### `loadChecks(checksfile)`

Loads and parses a JSON file containing validation checks.

**Parameters:**
- `checksfile` (string): Path to JSON checks file

**Returns:**
- Array of CSS selectors to validate

**Example:**
```javascript
const checks = loadChecks('checks.json');
// Returns: ["h1", ".navigation", ".logo", ...]
```

#### `checkURLFile(html, checksfile)`

Validates HTML content from a URL against checks configuration.

**Parameters:**
- `html` (string): HTML content as string
- `checksfile` (string): Path to JSON checks file

**Returns:**
- Prints JSON results to console

**Example:**
```javascript
// This function is called internally by getURL
checkURLFile('<html><h1>Test</h1></html>', 'checks.json');
```

#### `getURL(url, checksfile)`

Fetches HTML content from a URL and validates it.

**Parameters:**
- `url` (string): URL to fetch HTML from
- `checksfile` (string): Path to JSON checks file

**Returns:**
- Prints validation results to console

**Example:**
```javascript
getURL('http://example.com', 'checks.json');
```

#### `clone(fn)`

Creates a clone of a function (workaround for commander.js issue).

**Parameters:**
- `fn` (function): Function to clone

**Returns:**
- Cloned function

## Checks Configuration Format

The checks file should be a JSON array of CSS selectors:

```json
[
    "h1",
    ".navigation", 
    ".logo",
    ".about",
    "#main-content",
    "div.container"
]
```

### Supported Selectors

- **Element selectors**: `h1`, `div`, `p`
- **Class selectors**: `.navigation`, `.logo` 
- **ID selectors**: `#header`, `#footer`
- **Complex selectors**: `div.container`, `p.lead`

## Error Handling

- **Missing files**: Process exits with code 1 and error message
- **Network errors**: Error object printed to console
- **Invalid JSON**: Process will crash with JSON parse error

## Dependencies

- **cheerio**: For HTML parsing and DOM manipulation
- **commander**: For command-line argument parsing  
- **request**: For fetching remote URLs
- **fs**: For file system operations

## Integration Examples

### Basic Validation
```javascript
const grader = require('./grader');
const results = grader.checkHtmlFile('page.html', 'checks.json');

if (results['h1']) {
    console.log('Page has required h1 element');
} else {
    console.log('Warning: Missing h1 element');
}
```

### Batch Validation
```javascript
const grader = require('./grader');
const files = ['page1.html', 'page2.html', 'page3.html'];

files.forEach(file => {
    const results = grader.checkHtmlFile(file, 'checks.json');
    const passed = Object.values(results).every(Boolean);
    console.log(`${file}: ${passed ? 'PASS' : 'FAIL'}`);
});
```