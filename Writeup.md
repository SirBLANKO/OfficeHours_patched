# Hold (OfficeHours): Forged booking transfers and private-note disclosure

**Location:** The `transfer_booking()` and `cancel_booking()` routes in `app.py`, and the forms in `templates/booking.html`.

**Problem:** The original application allows cancellation and transfer through GET requests and does not validate CSRF tokens. Transferring a booking also preserves the previous student's private note.

**Impact:** An attacker can create a link that transfers a signed-in student's booking to an attacker-controlled student account. If the student follows that link, their browser sends the login cookie automatically. The recipient can then view any private note attached to the transferred booking.

**Live demo:** Not deployed or tested as part of this review. Add the hosted URL before submitting.

## Steps to reproduce

Use an isolated copy of the original application with a fresh demo database. These steps change a demo booking's owner.

1. Install the dependencies and start the original application:

   ```bash
   python -m pip install -r requirements.txt
   python app.py
   ```

2. Open http://localhost:3000.
3. Sign in as `lea@campus.edu` using the original demo password, `campus123`.
4. Open Lea's booking containing a private note. Record the booking ID from its URL.
5. While signed in as Lea, visit the following URL, replacing `BOOKING_ID` with that ID:

   ```text
   http://localhost:3000/bookings/BOOKING_ID/transfer?email=nico@campus.edu
   ```

6. Observe that the application transfers the booking without requiring a protected form submission.
7. In a separate browser session, sign in as `nico@campus.edu` using `campus123`.
8. Open the transferred booking. The private note originally intended for Lea is visible to Nico.

To demonstrate the cross-site scenario, place the transfer URL in a link on a separate local test page, then follow it while signed in as Lea:

```html
<a href="http://localhost:3000/bookings/BOOKING_ID/transfer?email=nico%40campus.edu">
  View office-hours information
</a>
```

The attacker needs a student account and the target booking ID, but does not need the victim's password or session token.

**Expected behavior:** Visiting a link should not transfer or cancel a booking. A transfer should require an authorized form submission, and the previous student's private note should not become visible to the recipient.

**Observed behavior before the patch:** Local application tests confirmed that a GET request transferred the booking and preserved its private note. The complete cross-site browser interaction was not manually tested.

**Cause:** The application checks which user is signed in but does not verify that the state-changing request came from a form issued to that browser. The transfer SQL also treats the private note as part of the transferable booking rather than information belonging to the previous student.

## Code examples

### Vulnerable code before the patch

In `app.py`, transfer accepted both GET and POST:

```python
@app.get("/bookings/<int:booking_id>/transfer")
@app.post("/bookings/<int:booking_id>/transfer")
@login_required
def transfer_booking(booking_id):
    email = (request.values.get("email") or "").strip().lower()
```

`request.values` accepts the destination email from the URL query string as well as form data.

After checking the current owner and looking up the recipient, the route updated only the student ID:

```python
conn.execute(
    "UPDATE bookings SET student_id = ? WHERE id = ?",
    (other["id"], booking_id),
)
```

The private note remained in the booking row. The template displayed that note whenever the current user matched the booking's student ID, so transferring ownership also transferred access to the note.

Cancellation also accepted GET:

```python
@app.get("/bookings/<int:booking_id>/cancel")
@app.post("/bookings/<int:booking_id>/cancel")
```

In `templates/booking.html`, cancellation was a hyperlink and transfer used a GET form:

```html
<a href="{{ url_for('cancel_booking', booking_id=booking.id) }}">
  Cancel this hold
</a>

<form method="get"
      action="{{ url_for('transfer_booking', booking_id=booking.id) }}"
      class="stack">
```

### Patched code after the fix

In `app.py`, transfer now accepts only POST and reads the recipient from form data:

```python
@app.post("/bookings/<int:booking_id>/transfer")
@login_required
def transfer_booking(booking_id):
    email = (request.form.get("email") or "").strip().lower()
```

Cancellation also accepts only POST:

```python
@app.post("/bookings/<int:booking_id>/cancel")
@login_required
def cancel_booking(booking_id):
```

POST alone does not prevent CSRF. A shared request hook now validates a random token stored in the browser's signed Flask session:

```python
def csrf_token():
    if "csrf_token" not in session:
        session["csrf_token"] = secrets.token_hex(32)
    return session["csrf_token"]


@app.before_request
def protect_csrf():
    if request.method not in {"GET", "HEAD", "OPTIONS"}:
        expected = session.get("csrf_token")
        supplied = request.form.get("csrf_token", "")
        if not expected or not secrets.compare_digest(
            expected.encode(), supplied.encode()
        ):
            abort(
                400,
                description="Invalid form token. Reload the page and try again."
            )
```

The template context exposes the token helper:

```python
@app.context_processor
def inject_user():
    return {
        "current_user": current_user(),
        "csrf_token": csrf_token,
    }
```

Every POST form includes the token. The cancellation form is now:

```html
<form method="post"
      action="{{ url_for('cancel_booking', booking_id=booking.id) }}">
  <input type="hidden" name="csrf_token" value="{{ csrf_token() }}">
  <button type="submit">Cancel this hold</button>
</form>
```

The transfer form now begins with:

```html
<form method="post"
      action="{{ url_for('transfer_booking', booking_id=booking.id) }}"
      class="stack">
  <input type="hidden" name="csrf_token" value="{{ csrf_token() }}">
```

The transfer update now clears the private note and rechecks ownership in the same SQL statement:

```python
if other["id"] == current_user()["id"]:
    conn.close()
    return redirect(url_for("booking_detail", booking_id=booking_id))

# The note belongs to the previous student, not to the time slot.
updated = conn.execute(
    "UPDATE bookings SET student_id = ?, private_note = NULL "
    "WHERE id = ? AND student_id = ?",
    (other["id"], booking_id, current_user()["id"]),
).rowcount

if not updated:
    conn.close()
    abort(403)
```

Transferring to the same student leaves the booking and note unchanged. Transferring to a different student changes ownership and removes the note atomically.

**Fix:** Removed GET-based mutations, added CSRF validation to state-changing requests, changed the templates to protected POST forms, and cleared student-specific private notes during ownership transfers.

**Observed behavior after the patch:** GET and HEAD requests to the transfer and cancellation routes return HTTP 405. POST requests with missing or incorrect CSRF tokens return HTTP 400. Authorized transfers still work, but the recipient cannot see the previous student's private note.

## Additional security changes

The patched repository also includes:

- Removal of the device-handoff link and authentication through the `sid` query parameter.
- HttpOnly and SameSite=Lax cookies, with Secure enabled by default for HTTPS.
- A server-side session lifetime of 14 days.
- Logout cleanup that prevents the authentication cookie from being restored.
- Booking access and cancellation restricted to the student owner or the TA assigned to the slot.
- Explicit demo seeding with operator-supplied passwords instead of automatic creation of accounts with published passwords.
- A required deployment secret instead of a built-in fallback.
- Login and registration throttling, request-size limits, and security response headers.
- Safer Docker defaults and updated dependencies.

The TA authorization change assumes that TAs manage their own slots rather than acting as department-wide administrators.

## Verification

Run the regression suite from the patched application folder:

```bash
python -m unittest -v
python -m pip check
```

The tests use temporary SQLite databases and synthetic accounts.

| Test | Actual local result |
|---|---|
| GET and HEAD cancellation/transfer | Rejected with HTTP 405. |
| Missing, incorrect, foreign-session, or malformed CSRF token | Rejected with HTTP 400. |
| Authorized transfer | Booking transferred successfully. |
| Private note after transfer | Removed from the database and absent from the recipient's page. |
| Previous owner after transfer | Could no longer read, cancel, or transfer the booking. |
| Transfer to the same student | Preserved the private note. |
| Recipient supplied only in the query string | Did not transfer the booking. |
| Normal booking and cancellation | Continued to work. |
| TA slot creation | Continued to work. |
| Unrelated student or TA access | Rejected with HTTP 403. |
| Session token supplied in a URL | Did not authenticate the requester or override their cookie. |
| Expired or logged-out session replay | Did not authenticate the requester. |
| Login throttling and oversized requests | Returned HTTP 429 and HTTP 413 respectively. |

All 13 automated regression tests passed. Python syntax checks and dependency consistency checks also passed.

## Hosted testing

No hosted deployment was tested. Verification used Flask's local test client and temporary SQLite databases. Browser enforcement of cookie policies, HTTPS configuration, and Docker/Gunicorn execution still require deployment testing.

Before updating an existing deployment, reset accounts that used the original demo passwords and revoke old database sessions. Copying the patched code or changing Flask's secret key does not automatically revoke the separate database-backed login tokens.

## Summary

The original application allowed a signed-in browser to change booking ownership through an unprotected GET request. Because the private note remained attached to the booking, the recipient could also obtain information intended for the previous student.

The patch requires authorized POST submissions with CSRF tokens and removes the previous student's private note when ownership changes. Local regression tests confirm that the malicious request patterns are rejected while normal booking, cancellation, transfer, and TA slot creation continue to work.
