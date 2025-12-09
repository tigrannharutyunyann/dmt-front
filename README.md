# Anti-DDoS Protection Website

A comprehensive, fully functional multi-page website for learning about, detecting, and mitigating Distributed Denial of Service (DDoS) attacks. Built with pure HTML5, CSS3, and vanilla JavaScript (ES6+).

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [File Structure](#file-structure)
- [Technologies Used](#technologies-used)
- [Getting Started](#getting-started)
- [Pages Description](#pages-description)
- [Authentication System](#authentication-system)
- [Detection Simulation](#detection-simulation)
- [Theme System](#theme-system)
- [Browser Compatibility](#browser-compatibility)
- [Future Improvements](#future-improvements)

## Overview

The Anti-DDoS Defense Hub is an educational platform designed to help individuals and organizations understand, detect, and mitigate DDoS attacks. The website features:

- **Interactive Detection Tool**: Simulate DDoS attack detection with real-time traffic visualization
- **Comprehensive Mitigation Guide**: Learn about various defense strategies with interactive accordions
- **Educational Resources**: Access curated resources from leading cybersecurity organizations
- **Modern UI/UX**: Dark/Light mode with cyber-themed neon aesthetics
- **Mock Authentication**: Client-side user registration and login system

## Features

### Core Functionality
- Fully responsive design (mobile, tablet, desktop)
- Dark/Light mode toggle with LocalStorage persistence
- Global navigation bar and footer on all pages
- Client-side form validation
- Password strength indicator
- Mock authentication system (LocalStorage-based)
- DDoS detection simulation with traffic graphs
- Interactive mitigation guide with accordions
- Dynamic resource loading and search
- Contact form with validation
- Animated network visualization
- 404 error page with cyber theme

### Design Features
- Cyber-themed dark neon aesthetic
- Animated grid background
- Neon glow effects on interactive elements
- Canvas-based traffic visualization
- Smooth animations and transitions
- Mobile-first responsive design

## File Structure

```
anti-ddos-website/

 index.html          # Home page with hero section and features
 detect.html         # DDoS detection tool with simulation
 mitigate.html       # Mitigation guide with accordions
 resources.html      # Educational resources with search
 about.html          # About page with contact form
 404.html            # Custom 404 error page
 login.html          # User login page
 register.html       # User registration page

 css/
    styles.css      # Complete stylesheet with themes

 js/
    scripts.js      # All JavaScript functionality

 assets/
    images/         # Image assets (placeholder)
    fonts/          # Font assets (placeholder)

 README.md           # This file
```

## Technologies Used

- **HTML5**: Semantic markup, forms, canvas API
- **CSS3**: 
  - CSS Variables for theming
  - Flexbox and Grid layouts
  - Animations and transitions
  - Media queries for responsiveness
- **JavaScript (ES6+)**:
  - LocalStorage API
  - Canvas API for graphics
  - Fetch API (for future enhancements)
  - Event delegation
  - Module pattern
- **No Frameworks**: Pure vanilla JavaScript, no dependencies

## Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- A local web server (optional, but recommended)

### Installation

1. **Clone or download** this repository to your local machine

2. **Navigate** to the project directory:
   ```bash
   cd anti-ddos-website
   ```

3. **Open in browser**:
   - **Option 1**: Simply open `index.html` directly in your browser
   - **Option 2**: Use a local server (recommended):
     ```bash
     # Using Python 3
     python -m http.server 8000
     
     # Using Node.js (http-server)
     npx http-server
     
     # Using PHP
     php -S localhost:8000
     ```
     Then navigate to `http://localhost:8000/anti-ddos-website/`

### Running Locally

The website works entirely client-side, so no backend server is required. All data is stored in the browser's LocalStorage.

## Pages Description

### 1. **index.html** (Home Page)
- Hero section with animated background
- Feature cards showcasing main tools
- Explanation of DDoS attacks
- Animated network visualization canvas
- Quick access buttons to all major sections

### 2. **detect.html** (Detection Tool)
- Domain/IP input form
- Simulated DDoS detection analysis
- Real-time traffic graph visualization
- Color-coded results (green/yellow/red)
- Animated traffic patterns

### 3. **mitigate.html** (Mitigation Guide)
- Expandable accordion sections:
  - Rate Limiting
  - Web Application Firewall (WAF)
  - Content Delivery Network (CDN)
  - IP Blacklist/Whitelist
  - Bot Filtering
- Interactive mitigation simulation
- Effectiveness calculator

### 4. **resources.html** (Resources)
- Curated list of DDoS protection resources
- Search/filter functionality
- Dynamic resource loading
- External links to authoritative sources

### 5. **about.html** (About Page)
- Project information and mission
- Contact form with validation
- Map placeholder
- Disclaimer information

### 6. **404.html** (Error Page)
- Cyber-themed "Page Under Attack" message
- Navigation back to home

### 7. **login.html** (Login)
- Email and password authentication
- Form validation
- Password strength indicator
- Redirect to home on success

### 8. **register.html** (Registration)
- Username, email, password fields
- Password confirmation
- Real-time password strength meter
- Client-side validation
- Redirect to login on success

## Authentication System

### How It Works

The authentication system uses **LocalStorage** to simulate a backend:

1. **Registration**:
   - User data is stored in LocalStorage under the key `users`
   - Passwords are base64 encoded (NOT encrypted - for demo only!)
   - Each user gets a unique ID and timestamp

2. **Login**:
   - Credentials are checked against stored users
   - On success, user session is stored in `currentUser` key
   - Redirects to home page

3. **Session Management**:
   - Current user data persists across page reloads
   - Can be cleared by calling `logoutUser()` function

### Important Security Note

 **This is a DEMO system only!** 
- Passwords are base64 encoded, NOT encrypted
- Data is stored client-side only
- **DO NOT use real passwords**
- **DO NOT use in production**
- This is for educational/demonstration purposes

### Usage Example

```javascript
// Register a new user (happens automatically via form)
registerUser('username', 'email@example.com', 'password');

// Login (happens automatically via form)
loginUser('email@example.com', 'password');

// Check if user is logged in
if (isLoggedIn()) {
    const user = getCurrentUser();
    console.log('Logged in as:', user.username);
}

// Logout
logoutUser();
```

## Detection Simulation

### How Detection Works

The detection tool simulates DDoS attack analysis:

1. **Traffic Generation**:
   - Generates 100 data points representing traffic over time
   - Simulates normal traffic with random spikes
   - Creates realistic attack patterns

2. **Analysis Algorithm**:
   - Calculates average traffic
   - Identifies traffic spikes
   - Determines risk level based on:
     - Peak traffic vs average
     - Number of anomalies
     - Traffic pattern consistency

3. **Results Display**:
   - **Green (Safe)**: Normal traffic patterns
   - **Yellow (Warning)**: Unusual patterns detected
   - **Red (Danger)**: High-intensity attack detected

4. **Visualization**:
   - Canvas-based line graph
   - Real-time animation
   - Color-coded data points

### Detection Algorithm

```javascript
// Simplified algorithm
- Calculate average traffic
- Identify spikes (> 2x average)
- Count anomalies
- Risk = (peak/average - 1) * 30
- If spikes > 10 or peak > 3x average  CRITICAL
- If spikes > 5 or peak > 2x average  WARNING
- Otherwise  SAFE
```

## Theme System

### Dark/Light Mode

The website features a comprehensive theme system:

1. **Default Theme**: Dark mode (cyber aesthetic)
2. **Light Mode**: Professional light theme
3. **Auto-detection**: Detects system preference on first load
4. **Persistence**: Theme preference saved in LocalStorage
5. **Smooth Transitions**: All elements transition smoothly

### Theme Variables

CSS variables are used for easy theming:

```css
/* Dark Mode */
--bg-primary: #0a0e1a
--accent-primary: #00ff88 (neon green)
--accent-secondary: #00d4ff (neon blue)

/* Light Mode */
--bg-primary: #ffffff
--accent-primary: #0969da (professional blue)
```

### Toggle Theme

Users can toggle themes using the button in the navigation bar. The preference is automatically saved.

## Browser Compatibility

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Opera (latest)
- Internet Explorer (not supported - uses ES6+)

## Future Improvements

### Potential Enhancements

1. **Backend Integration**:
   - Real authentication system
   - Database for user management
   - Server-side detection analysis

2. **Enhanced Detection**:
   - Real-time traffic monitoring
   - Integration with actual network data
   - Machine learning-based anomaly detection

3. **Additional Features**:
   - User dashboard
   - Attack history tracking
   - Email notifications
   - API integration for real services

4. **Performance**:
   - Service worker for offline support
   - Lazy loading for resources
   - Image optimization

5. **Accessibility**:
   - ARIA labels
   - Keyboard navigation improvements
   - Screen reader optimization

6. **Testing**:
   - Unit tests for JavaScript functions
   - E2E tests for user flows
   - Cross-browser testing

## Code Structure

### JavaScript Organization

The `scripts.js` file is organized into sections:

1. **Utility Functions**: Helper functions ($, qs, show, hide)
2. **Theme Management**: Dark/light mode toggle
3. **Navigation**: Active link highlighting
4. **Authentication**: User registration and login
5. **Form Validation**: Field validation and error handling
6. **Detection**: DDoS detection simulation
7. **Visualization**: Canvas graph drawing
8. **Accordion**: Expandable sections
9. **Resources**: Dynamic resource loading
10. **Contact Form**: Form submission handling

### CSS Organization

The `styles.css` file follows this structure:

1. **Reset & Variables**: CSS reset and theme variables
2. **Typography**: Font styles and text formatting
3. **Layout**: Grid, flexbox, containers
4. **Components**: Buttons, cards, forms
5. **Pages**: Page-specific styles
6. **Responsive**: Media queries
7. **Utilities**: Helper classes

## Troubleshooting

### Common Issues

1. **Styles not loading**:
   - Check file paths (should be `../css/styles.css`)
   - Ensure files are in correct directories
   - Check browser console for errors

2. **JavaScript not working**:
   - Check browser console for errors
   - Ensure scripts.js is loaded
   - Verify LocalStorage is enabled

3. **Theme not persisting**:
   - Clear browser cache
   - Check LocalStorage in DevTools
   - Verify theme toggle is working

4. **Canvas not displaying**:
   - Check canvas element exists
   - Verify JavaScript is loaded
   - Check browser console for errors

## License

This project is for educational purposes only. Feel free to use, modify, and distribute for learning purposes.

## Development Notes

- All code is commented for clarity
- Follows modern JavaScript best practices
- Uses semantic HTML5
- CSS follows BEM-like naming conventions
- No external dependencies

## Contributing

This is an educational project. Suggestions and improvements are welcome!

## Contact

For questions or feedback, use the contact form on the About page.

---

**Built with  for cybersecurity education**

*Remember: This is a demonstration/educational tool. Always consult with qualified security professionals for production environments.*
