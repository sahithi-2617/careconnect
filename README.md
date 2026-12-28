# CareConnect – Patient Appointment Portal

A beginner-friendly front-end demonstration project for the club problem statement.

## Features
- Sample doctor directory
- Appointment date and time-slot selection
- Prevents two active bookings for the same doctor/date/time in this browser
- Patient name and 10-digit phone validation
- View, reschedule and cancel appointments
- Saves demo bookings in browser localStorage

## Run locally
1. Download and extract the ZIP.
2. Open `index.html` in Chrome, Edge, or Firefox.
3. Try booking a sample appointment.

No installation or build command is required.

## Publish with GitHub Pages
1. Create a public GitHub repository named `careconnect-patient-portal`.
2. Upload `index.html` and `README.md` to the repository root.
3. Open Settings → Pages.
4. Under Build and deployment choose **Deploy from a branch**.
5. Choose branch `main` and folder `/(root)`, then Save.
6. Wait for deployment and open the URL shown in Settings → Pages. For a project repository it normally looks like `https://YOUR-USERNAME.github.io/careconnect-patient-portal/`.

## Important limitations
This is a front-end prototype. It stores sample bookings only in the current browser using localStorage. It has no server, database, login, email/SMS notifications, doctor/admin dashboard, or secure patient-data handling. Do not enter real patient information. A real hospital deployment needs a secure backend, database, authentication, access controls, HTTPS, backups, and applicable privacy/security compliance.
