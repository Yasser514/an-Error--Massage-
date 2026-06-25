# Attractive Error Alert

A polished, accessible, and animated error alert component built with vanilla HTML, CSS, and JavaScript. Perfect for displaying dismissible error messages with a modern design.

## Features

✨ **Modern Design**
- Gradient background with subtle shadows
- Red accent stripe on the left with icon
- Smooth entrance animation (slide-in effect)
- Responsive layout for all screen sizes

♿ **Accessibility**
- ARIA live region (`role="alert"`, `aria-live="assertive"`)
- Atomic announcements (`aria-atomic="true"`)
- Keyboard-accessible close button with focus ring
- Screen reader-only dismiss label
- Semantic HTML structure

⚡ **Smooth Interactions**
- Entrance animation: 280ms slide-in with cubic-bezier easing
- Exit animation: 260ms fade-out with scale
- Hover effects on close button
- Respects `prefers-reduced-motion` for accessibility

🎯 **Progressive Enhancement**
- Works without JavaScript (alert displays)
- Vanilla JS for dismiss functionality (no dependencies)
- Automatic removal from DOM after close animation

## Structure

├── styles.css # All styling and animations ├── index.html # HTML markup with embedded script └── README.md # This file

Code

## Usage

### HTML

Include the alert in your page:

```html
<div id="errorAlert" role="alert" aria-live="assertive" aria-atomic="true" class="alert">
  <div class="alert__icon" aria-hidden="true">
    <!-- SVG icon here -->
  </div>

  <div class="alert__content">
    <div class="alert__title">
      <span>Error!</span>
    </div>
    <div class="alert__message">
      Something went wrong while saving changes. Please try again, or contact support if the problem persists.
    </div>
  </div>

  <button type="button" class="alert__close" aria-label="Dismiss error" data-dismiss="#errorAlert">
    <span class="sr-only">Dismiss</span>
    <!-- Close icon SVG -->
  </button>
</div>
Customization
Colors
Modify CSS variables in :root:

CSS
:root {
  --bg: #fff7f7;              /* Background tint */
  --accent: #ef4444;          /* Primary alert color (red-500) */
  --accent-dark: #b91c1c;     /* Darker variant (red-700) */
  --text: #1f2937;            /* Text color */
  --muted: #6b7280;           /* Secondary text */
  --shadow: 0 8px 30px rgba(15,23,42,0.08);
  --radius: 12px;
  --max-w: 720px;             /* Alert max width */
}
Animation Speed
Adjust keyframe timing and transition durations:

CSS
.alert {
  animation: alert-slide-in .28s cubic-bezier(.2,.9,.2,1) both;
}

.alert--closing {
  transition: opacity .26s ease, transform .26s ease, /* ... */;
}
Update the JavaScript timeout to match:

JavaScript
const removeAfter = 300; // Match CSS durations
Messages
Update the title and message text directly in the HTML:

HTML
<div class="alert__title">
  <span>Warning!</span>
</div>
<div class="alert__message">
  Your custom message here.
</div>
How It Works
Styling
Left accent stripe: ::before pseudo-element with gradient
Icon background: Subtle gradient with rounded corners
Shadow: Subtle elevation effect for depth
Layout: Flexbox for responsive alignment
JavaScript
Listens for clicks on elements with data-dismiss attribute
Adds alert--closing class to trigger fade-out animation
Waits 300ms for animation to complete
Removes element from DOM to prevent focus traps
Accessibility
Live region announces alert to screen readers
Icon marked with aria-hidden to avoid duplication
Close button has descriptive aria-label
Focus ring visible on button interaction
Respects system motion preferences
Browser Support
All modern browsers (Chrome, Firefox, Safari, Edge)
CSS Grid/Flexbox required
CSS animations and transitions support required
JavaScript ES5+ compatible
Responsive Breakpoints
On screens ≤ 520px:

Reduced padding (12px)
Smaller icon (40px)
Smaller fonts (14px title, 12px message)
License
Free to use and modify. Attribution appreciated but not required.
