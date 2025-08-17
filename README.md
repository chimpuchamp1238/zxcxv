# La Maré — Coastal Restaurant Website

This repository contains a responsive, multi-page restaurant website built with HTML, Tailwind CSS (via CDN), and vanilla JavaScript. The site is fully fluid and designed to fill the full width of the viewport on all devices (no fixed max-width containers are used).

Files
- index.html — Home / Hero, menu preview with filters, highlights, reservation modal.
- about.html — Story, team, gallery, sustainability.
- contact.html — Contact form, map placeholder, hours and address.

Styling & Fonts
- Tailwind CSS is loaded using the official CDN (https://cdn.tailwindcss.com).
- Google Fonts used: Playfair Display (headings) and Inter (body). Each HTML file includes a comment noting the fonts in the required format, e.g.:
  <!-- {{font: Playfair Display}} -->
  <!-- {{font: Inter}} -->

Images
- Image placeholders use the special format the system expects, for example:
  <img src="https://images.unsplash.com/photo-1583603917697-b9240c6f845b?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w3ODkyNDZ8MHwxfHNlYXJjaHw0fHxhJTIwZGV0YWlsZWQlMjBkZXNjcmlwdGlvbiUyMG9mJTIwdGhlJTIwaW1hZ2V8ZW58MHwwfHx8MTc1NTAwOTEyMHww&ixlib=rb-4.1.0&q=80&w=1080" />
- Replace those placeholders or let the system fetch appropriate images automatically.

Design Notes & Features
- Full-width layout: main wrappers use w-full and max-w-none to ensure a fluid layout across devices.
- Responsive navigation with a mobile menu.
- Reservation modal (accessible from multiple buttons) with form validation and confirmation message.
- Menu section with client-side category filters.
- Contact form with basic validation and UI feedback.
- Subtle hover and transition effects using Tailwind utility classes.

How to use
- Open index.html in a browser to view the site locally.
- The images are placeholders and will render if your environment replaces the {{image: ...}} tokens with real image URLs.

Customization
- Update text, menu items, hours, and contact details directly in the HTML files.
- To modify fonts, update the Google Fonts link and the tailwind.config fontFamily entries in each HTML file.

Notes
- No server is required for client-side features (forms are demo-only and do not send emails).
- Ensure network access to Google Fonts and the Tailwind CDN for full styling.

If you'd like additional pages (events, private dining, careers) or a backend to process reservations, tell me what you prefer and I can extend the project.