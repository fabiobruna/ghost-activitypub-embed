# Future Improvements for Ghost ActivityPub Feed Embedder

This document tracks identified improvements for the codebase that are planned for future sessions.

## 1. Build Process & Minification
- **Issue**: The `README.md` refers to `ghap-embed.min.js`, but there is no automated script to generate it.
- **Action**: Add a `build` script to `package.json` using a tool like `terser` to ensure the minified version is always up-to-date with `ghap-embed.js`.

## 2. Accessibility (A11y)
- **Issue**: Some interactive elements lack proper labeling for screen readers.
- **Action**: 
    - Add `aria-label` to the "Copy handle" button.
    - Implement `aria-live="polite"` for the "Copied!" notification to ensure it's announced to users.

## 3. Security (XSS Prevention)
- **Issue**: Feed content (e.g., `note.content`, `profileData.summary`) is injected directly into the DOM using template literals.
- **Action**: Implement a basic sanitization step or use `DOMParser` to strip potentially malicious scripts from the ActivityPub data before rendering.

## 4. Performance & Reliability
- **Lazy Loading**: Add `loading="lazy"` to images in the feed to improve initial load performance.
- **Race Conditions**: Handle potential race conditions in `fetchFeed()`. If attributes change rapidly, multiple fetch requests might overlap. Implement an `AbortController` to cancel previous requests when a new one starts.

## 5. Code Structure
- **CSS Management**: The `styles` string is becoming very large.
- **Action**: Consider using **Constructable Stylesheets** (`new CSSStyleSheet()`) for better performance and cleaner separation of concerns in supported browsers.
