# Umarket
Open index.html in a browser. No build step.

Files:
- index.html: page shell (header, footer, mobile tab bar)
- styles.css: design system and all components
- app.js: data, routing, pages, cart, auth, seller dashboard

Data is stored in the browser (localStorage). To add a real backend (e.g. Supabase), replace the save()/S state calls in app.js.
