# OneTrip — Explore More, Travel Better

OneTrip is a responsive travel-app prototype / Progressive Web App (PWA).

## Main features
- Registration, login, logout, and separate demo admin role.
- 15+ destination packages with search and category filters.
- Destination detail gallery with swipe / previous-next controls.
- Non-package services: flight tickets, hotels, attraction tickets, and culinary planning.
- Cart, demo checkout, payment-method selection, and order history.
- User profile editing, phone number, and profile photo upload.
- Wishlist.
- Admin dashboard to replace destination gallery photos (multiple image upload).
- PWA manifest, service worker, and app icons.

## Demo admin
- Email: `admin@onetrip.demo`
- Password: `admin123`

## Important limitations
This is a front-end demonstration. Accounts, profile photos, cart, wishlist, orders, and admin photo changes are stored in the current browser/device (localStorage / IndexedDB). They are not shared between users' devices and are not backed by a real online database. Payment is simulated; no real payment is charged. Flight, hotel, attraction, and culinary prices/availability are illustrative and are not connected to providers.

For production use, connect a secure backend/database, implement server-side authentication and role permissions, store images in cloud storage, and integrate real booking/payment providers. Do not use the demo admin password in a production system.

## Deploy
Upload the contents of this folder to the connected GitHub repository. Vercel should deploy after the commit. If an older PWA version remains visible, close the installed app and refresh the website; the service-worker cache version has been updated.
