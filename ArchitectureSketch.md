# Hold (OfficeHours): Architecture

```mermaid
flowchart TD
    Browser["Student or TA Browser"]
    Server["Flask Server · Routes and Authentication"]
    DB[("SQLite Database")]
    Views["Jinja Templates"]

    Browser -->|"HTTP Request · Cookies and Form Data"| Server
    Server <-->|"Read / Write Data through db.py"| DB
    Server -->|"Page Data and CSRF Token Helper"| Views
    Views -->|"HTML Response"| Browser
```

- **Signing up:** The browser submits the registration form to `POST /register`. The route validates the CSRF token, applies rate limits, checks the `.edu` suffix and minimum name/password lengths, and inserts a student account into SQLite using a hashed password. The `.edu` check does not verify email ownership or enrollment.

- **Signing in:** `POST /login` retrieves the account by email and uses Werkzeug's `check_password_hash()` to verify the submitted password against the stored hash. On success, the server generates a random authentication token, inserts it into the `sessions` table, and sends it in the `hold_session` cookie.

- **Recognizing the user:** On subsequent requests, the browser sends the `hold_session` cookie. The server joins `sessions` with `users` to identify the account. The patched application accepts only sessions created within the previous 14 days.

- **Two separate cookies:** `hold_session` contains the database-backed authentication token. Flask's signed `hold_flash` session cookie stores flash messages and the CSRF token. These cookies serve different purposes.

- **Public board:** `GET /` displays slots, TA names, times, locations, topics, and availability. Visitors do not need to sign in to view this page. It does not display private booking notes.

- **Booking a slot:** A signed-in student submits a protected form to `POST /slots/<slot_id>/book`. The server checks the role and slot availability before inserting a booking. SQLite's unique constraint on `bookings.slot_id` prevents two bookings for the same slot.

- **My bookings:** `GET /me` shows students their own bookings. For a TA, it shows slots assigned to that TA and the names of students who booked them.

- **Booking details:** `GET /bookings/<booking_id>` requires authentication. The patched route allows the student owner or the TA assigned to the slot. The template displays the private note only to the student owner.

- **Cancelling a booking:** `POST /bookings/<booking_id>/cancel` requires a valid CSRF token and authorization as the student owner or assigned TA. It deletes the booking row, making the slot available again.

- **Transferring a booking:** `POST /bookings/<booking_id>/transfer` requires a valid CSRF token and the current student owner's authorization. The destination email must match another student account. The update changes ownership and clears the old student's private note in one SQL statement.

- **Posting office hours:** TA accounts submit a protected form to `POST /slots`. The server creates a slot with the signed-in TA's user ID. Student accounts cannot create slots.

- **Signing out:** `POST /logout` validates the CSRF token, deletes the current authentication token from SQLite, clears the Flask session, and removes the authentication cookie.

- **Original device handoff:** The original "My bookings" page generated a URL containing the login token as `sid`. Opening that URL authenticated another browser as the same user. The patched application removes this link and ignores URL-based authentication tokens; users sign in separately on another device.

- **CSRF protection:** Every state-changing form includes a hidden random token associated with the browser's signed Flask session. The server rejects missing or incorrect tokens before executing the action. Cancel and transfer no longer accept GET requests.

- **Page rendering:** Flask routes pass database results to Jinja templates, which generate HTML with automatic escaping. Static CSS provides the styling.

- **Database structure:** `users` stores accounts and password hashes; `sessions` stores authentication tokens; `slots` stores TA office hours; `bookings` connects students to slots and stores private notes. The patch adds `auth_limits` to track authentication attempts.

- **Demo setup:** `seed.py` creates optional sample users, slots, and bookings. In the patched version it is run explicitly with operator-supplied passwords, rather than automatically creating accounts with published credentials.

- **Hosting:** The Docker configuration runs Flask through Gunicorn and persists SQLite data in a volume. A public deployment should use HTTPS through the hosting platform or a reverse proxy. The architecture above describes application data flow; hosted deployment was not tested during the local review.
