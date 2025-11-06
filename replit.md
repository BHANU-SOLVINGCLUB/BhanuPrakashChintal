# vCard Personal Portfolio

## Overview

This is a static personal portfolio website built with vanilla HTML, CSS, and JavaScript. The project provides a professional vCard-style presentation for showcasing personal information, skills, and testimonials. It features a responsive design with mobile-friendly sidebar navigation and modal interactions for testimonials. The template uses modern CSS with custom properties and gradients, styled with the Poppins font family from Google Fonts.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Technology Stack**: Pure HTML5, CSS3, and vanilla JavaScript (no frameworks or build tools)

**Design Pattern**: Component-based structure using semantic HTML with data attributes for JavaScript selectors
- Rationale: Keeps the codebase simple and lightweight without framework overhead
- Trade-off: Manual DOM manipulation instead of reactive updates, but suitable for a static portfolio site

**CSS Organization**: Single stylesheet approach with CSS custom properties (CSS variables) for theming
- Color scheme managed through CSS variables in `:root`
- Gradient-based design system with predefined gradient patterns
- Responsive design using mobile-first approach
- Chosen approach simplifies maintenance and allows easy theming changes

**JavaScript Modules**: Event-driven architecture with utility functions
- `elementToggleFunc`: Reusable toggle utility for UI elements
- Modal system for testimonials with overlay
- Sidebar toggle for mobile navigation
- Rationale: Functional programming approach keeps code modular and testable

**Responsive Strategy**: Mobile-first design with sidebar that adapts to screen size
- Sidebar uses `data-sidebar` attribute for JavaScript targeting
- Toggle button (`data-sidebar-btn`) controls mobile sidebar visibility
- Pros: Clean separation of concerns between markup and behavior
- Cons: Requires JavaScript for mobile navigation to function

### Data Management

**Content Storage**: Static HTML content embedded directly in markup
- No backend or database required
- Content updates require HTML file modifications
- Trade-off: Simplicity over dynamic content management
- Suitable for portfolios that don't require frequent updates

**State Management**: DOM-based state using CSS classes
- Active states toggled via `.active` class
- Modal visibility controlled through class toggling on multiple elements
- Chosen for simplicity in a static site context

### Component Architecture

**Modal System**: Reusable testimonial modal with data attribute selectors
- `data-testimonials-item`: Clickable testimonial cards
- `data-modal-container`: Modal wrapper
- `data-modal-img`, `data-modal-title`, `data-modal-text`: Content injection points
- `data-overlay`: Background overlay for modal
- Pattern allows multiple testimonials to share single modal instance

**Sidebar Component**: Toggle-based navigation for mobile devices
- `data-sidebar`: Main sidebar container
- `data-sidebar-btn`: Toggle trigger
- Accessibility consideration: Could be enhanced with ARIA attributes

## External Dependencies

### Third-Party Services

**Google Fonts**: Typography service
- Font family: Poppins (weights: 300, 400, 500, 600)
- Preconnect optimization to `fonts.googleapis.com` and `fonts.gstatic.com`
- Improves page load performance with `crossorigin` attribute

### Asset Dependencies

**Favicon**: Custom logo served from `./assets/images/logo.ico`

**Stylesheet**: Single CSS file at `./assets/css/style.css`

**JavaScript**: Single script file at `./assets/js/script.js`

### Development Dependencies

**npm**: Package manager with update notifier configuration
- Config stored in `.config/configstore/update-notifier-npm.json`
- Used for development tooling, though project itself has no build step

### Browser APIs

**DOM APIs**: Standard browser APIs used throughout
- `querySelector` and `querySelectorAll` for element selection
- `classList` API for class manipulation
- `addEventListener` for event handling
- Browser compatibility: Modern browsers (ES6+ features used like `const`, arrow functions)