```mermaid
flowchart TD
    Browser["Student or TA Browser"]
    Server["Flask Server<br/>Routes and Sessions"]
    DB[("SQLite Database<br/>users, slots, bookings, sessions")]
    Views["Jinja Templates"]

    Browser -->|"HTTP Request + hold_session cookie"| Server
    Server <-->|"Read / Write Data"| DB
    Server -->|"Page Data"| Views
    Views -->|"HTML Response"| Browser
```

- **How a login becomes a cookie:** When you sign in, the server checks your password, makes a random token, saves it in the `sessions` table, and sends it back as the `hold_session` cookie. The browser sends that cookie with every request after that, and the server looks up the token to see who you are.

- **Public board vs. booking detail:** The board (`/`) shows every slot to anyone, even when signed out. It shows the time, TA, topic, location, and whether the slot is taken. A booking detail page (`/bookings/<id>`) needs you to be signed in as the student who booked it (or a TA). It also shows the student their private TA note, if there is one.

- **Actions that change server state:** Holding a slot, cancelling, transferring, posting a slot (TA) and signing out. Before the patch, cancel and transfer also worked as plain GET links. After the patch, they only work with POST from the buttons on the booking page.

- **Device handoff link:** The link at the bottom of My bookings adds your session token to the URL (`/me?sid=...`). Opening it on another browser logs that browser in as you, so anyone who sees or gets the link can use your account.

- **Page rendering:** Routes read from and write to SQLite through `db.py`, then pass the results to Jinja templates, which produce the HTML for the browser.
