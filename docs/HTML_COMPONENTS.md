# HTML Components Documentation

The `index.html` file provides a Bootstrap-based landing page structure for the Bitstarter project. This document outlines all HTML components, CSS classes, and their intended usage.

## Overview

The landing page is built using Bootstrap 2.3.2 with custom CSS styling. It follows a grid-based layout with semantic sections for a startup/product landing page.

## Document Structure

### HTML5 Declaration
```html
<!DOCTYPE html>
<html lang="en">
```

### Head Section

#### Meta Information
- **Charset**: UTF-8 (note: typo in source - "uft-8" should be "utf-8")
- **Title**: "My First Bitstarter"
- **Language**: English (`lang="en"`)

#### Dependencies
- **Bootstrap CSS**: 2.3.2 from CloudFront CDN
  ```html
  <link type="text/css" rel="stylesheet" 
        href="https://d396qusza40orc.cloudfront.net/startup%2Fcode%2Fbootstrap-2.3.2.css">
  ```

## CSS Classes and Styling

### Layout Classes

#### Container System
- **`.container`**: Main wrapper with 960px width
- **`.row`**: Bootstrap row with 1px solid border for visual debugging
- **`.span2`**, **`.span4`**, **`.span6`**, **`.span12`**: Bootstrap grid columns

#### Section Classes
All sections have 10px vertical padding:

| Class | Purpose | Layout |
|-------|---------|---------|
| `.navigation` | Top navigation bar | Full width |
| `.pitch` | Main value proposition | Two-column |
| `.section1` | Marketing section 1 | Full width |
| `.section2` | Marketing section 2 | Full width |
| `.faq` | Frequently asked questions | Full width |
| `.footer` | Site footer | Full width |

### Component Classes

#### Navigation Components
- **`.logo`**: Brand/logo area (span2)
- **`.blank`**: Spacer/content area (span6)
- **`.about`**: About/menu area (span4)

#### Content Components
- **`.heading`**: Main page title (span12)
- **`.subheading`**: Subtitle/tagline (span12)

#### Interactive Components
All have 1px dotted border and centered text:

| Class | Height | Purpose |
|-------|--------|---------|
| `.video` | 124px | Video placeholder |
| `.thermometer` | 40px | Progress indicator |
| `.order` | 40px | Call-to-action button |
| `.social` | 40px | Social media links |

### Typography Classes
- **`.lead`**: Bootstrap lead paragraph with 15px top padding

## Page Structure

### 1. Navigation Section
```html
<div class="row navigation">
  <div class="span2 logo">Logo</div>
  <div class="span6 blank">Blank</div>
  <div class="span4 about">About</div>
</div>
```

**Purpose**: Top navigation bar  
**Layout**: 2+6+4 = 12 column grid  
**Components**: Logo, spacer, about/menu  

### 2. Heading Section
```html
<div class="row heading">
  <div class="span12">
    <h1>Bitstarter Title</h1>
  </div>
</div>
```

**Purpose**: Main page title  
**Layout**: Full width (12 columns)  
**Content**: H1 heading element  

### 3. Subheading Section
```html
<div class="row subheading">
  <div class="span12">
    <p class="lead">This is my first Bitstarter project.</p>
  </div>
</div>
```

**Purpose**: Subtitle/description  
**Layout**: Full width (12 columns)  
**Content**: Lead paragraph  

### 4. Pitch Section
```html
<div class="row pitch">
  <div class="span6 video">Video</div>
  <div class="span6">
    <div class="thermometer">Thermometer</div>
    <div class="order">Order</div>
    <div class="social">Social</div>
  </div>
</div>
```

**Purpose**: Main value proposition area  
**Layout**: 6+6 = 12 column split  
**Left**: Video placeholder  
**Right**: Action items (thermometer, order, social)  

### 5. Marketing Sections
```html
<div class="row section1">
  <div class="span12">Marketing Section 1</div>
</div>

<div class="row section2">
  <div class="span12">Marketing Section 2</div>
</div>
```

**Purpose**: Additional content/features  
**Layout**: Full width (12 columns each)  
**Content**: Placeholder text  

### 6. FAQ Section
```html
<div class="row faq">
  <div class="span12">FAQ</div>
</div>
```

**Purpose**: Frequently asked questions  
**Layout**: Full width (12 columns)  
**Content**: Placeholder text  

### 7. Footer Section
```html
<div class="row footer">
  <div class="span12">Footer</div>
</div>
```

**Purpose**: Site footer  
**Layout**: Full width (12 columns)  
**Content**: Placeholder text  

## CSS Customizations

### Body Styling
```css
body {
  padding-top: 20px;
  padding-bottom: 40px;
}
```

### Container Width
```css
.container {
  width: 960px;
}
```

### Typography
```css
p.lead {
  padding-top: 15px;
}
```

### Section Spacing
```css
.navigation, .pitch, .section1, .section2, .faq, .footer {
  padding: 10px 0px 10px 0px;
}
```

### Component Styling
```css
.video, .thermometer, .order, .social {
  border: 1px dotted;
  text-align: center;
}

.video {
  height: 124px;
  line-height: 124px;
}

.thermometer, .order, .social {
  height: 40px;
  line-height: 40px;
}
```

### Debug Styling
```css
div.row {
  border: 1px solid;
}
```

## Usage Examples

### Customizing Content

#### Update Page Title
```html
<h1>Your Startup Name</h1>
```

#### Update Tagline
```html
<p class="lead">Your compelling value proposition here.</p>
```

#### Replace Video Placeholder
```html
<div class="span6 video">
  <iframe width="480" height="120" src="https://www.youtube.com/embed/VIDEO_ID"></iframe>
</div>
```

### Extending Components

#### Add Real Navigation
```html
<div class="span2 logo">
  <img src="logo.png" alt="Company Logo">
</div>
<div class="span6 blank">
  <nav>
    <ul class="nav">
      <li><a href="#features">Features</a></li>
      <li><a href="#pricing">Pricing</a></li>
    </ul>
  </nav>
</div>
<div class="span4 about">
  <a href="#about" class="btn btn-primary">Learn More</a>
</div>
```

#### Add Progress Thermometer
```html
<div class="thermometer">
  <div class="progress progress-striped">
    <div class="bar" style="width: 60%"></div>
  </div>
  <p>$60,000 of $100,000 goal</p>
</div>
```

#### Add Social Buttons
```html
<div class="social">
  <a href="#" class="btn btn-facebook">Facebook</a>
  <a href="#" class="btn btn-twitter">Twitter</a>
  <a href="#" class="btn btn-linkedin">LinkedIn</a>
</div>
```

## Responsive Design Considerations

### Bootstrap 2.3.2 Limitations
- Not mobile-first responsive
- Fixed-width container (960px)
- Basic responsive features available with additional CSS

### Making it Responsive
```html
<!-- Add viewport meta tag -->
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<!-- Add responsive CSS -->
<link href="bootstrap-responsive.css" rel="stylesheet">
```

### Mobile Optimization
```css
@media (max-width: 768px) {
  .container {
    width: 100%;
    padding: 0 20px;
  }
  
  .video {
    height: auto;
    min-height: 200px;
  }
}
```

## Accessibility Improvements

### Semantic HTML
```html
<header class="row navigation">
  <div class="span2 logo">
    <h2>Company Name</h2>
  </div>
  <nav class="span6 blank">
    <!-- Navigation items -->
  </nav>
</header>

<main>
  <section class="row heading">
    <h1>Main Heading</h1>
  </section>
</main>

<footer class="row footer">
  <!-- Footer content -->
</footer>
```

### ARIA Labels
```html
<div class="thermometer" role="progressbar" aria-valuenow="60" aria-valuemin="0" aria-valuemax="100">
  Progress: 60%
</div>
```

### Alt Text and Labels
```html
<img src="logo.png" alt="Company Logo">
<label for="email">Email Address</label>
<input type="email" id="email" name="email">
```

## Testing and Validation

### HTML Validation
The page can be validated using the included grader tool:
```bash
node grader.js -f index.html -c checks.json
```

### Expected Elements
Based on `checks.json`, the page should contain:
- `h1` element
- `.navigation` class
- `.logo` class  
- `.blank` class
- `.about` class
- `.heading` class
- `.subheading` class
- `.pitch` class
- `.video` class
- `.thermometer` class
- `.order` class
- `.social` class
- `.section1` class
- `.section2` class
- `.faq` class
- `.footer` class

### Browser Testing
Test in multiple browsers:
- Chrome/Chromium
- Firefox
- Safari
- Internet Explorer 9+ (for Bootstrap 2.3.2 compatibility)

## Performance Optimization

### Image Optimization
```html
<!-- Add optimized images -->
<img src="logo-optimized.webp" alt="Logo" loading="lazy">
```

### CSS Minification
Consider minifying custom CSS for production.

### CDN Considerations
Bootstrap is loaded from CloudFront CDN - ensure fallback for offline development:
```html
<link href="https://cdn.example.com/bootstrap.css" rel="stylesheet">
<script>
  if (!window.jQuery) {
    document.write('<link rel="stylesheet" href="local/bootstrap.css">');
  }
</script>
```