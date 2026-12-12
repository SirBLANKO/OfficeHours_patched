# Hold (OfficeHours): Architecture

```mermaid
flowchart TD
    Browser["Student or TA Browser"]
    Server["Flask Server · Routes and Sessions"]
    DB[("SQLite Database")]
    Views["Jinja Templates"]

    Browser -->|"HTTP Request"| Server
    Server <-->|"Read / Write Data"| DB
    Server -->|"Page Data"| Views
    Views -->|"HTML Response"| Browser
```

- **Signing up and signing in:** Registration creates a student account with a hashed password. Login verifies the password, stores a random session token in SQLite, and sends it to the browser in the `hold_session` cookie. The browser sends that cookie on later requests.

- **Public board and booking details:** Anyone can view available office-hour slots. Booking details require authentication and ownership checks. Private notes are displayed only to the student who owns the booking.

- **Booking actions:** Students can book, cancel, or transfer slots. These actions use POST requests with CSRF tokens. Transfers clear the previous student's private note. Signing out deletes the current session and clears its cookie.

- **TA accounts:** TAs can create office-hour slots and view their schedules. The patched application limits their booking access and cancellation authority to their own slots.

- **Device handoff:** The original handoff link included a reusable login token in the URL. The patch removes this link and requires users to sign in separately on another browser.

- **Page rendering:** Flask reads and updates SQLite through `db.py`, then passes results to Jinja templates to generate HTML.
