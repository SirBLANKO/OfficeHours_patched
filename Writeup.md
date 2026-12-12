# Hold (OfficeHours): Booking transfer by link (CSRF)

**Location:** The `cancel_booking()` and `transfer_booking()` routes in `app.py`, and the cancel/transfer forms in `templates/booking.html`.

**Problem:** Cancelling and transferring a booking work with a plain GET request, so just opening a link can do it. The transfer email can be put right in the URL. When a booking is transferred, the private TA note stays attached, so the new owner can read it.

**Impact:** A student (Nico) can send another student (Lea) a link. If Lea clicks it while she is signed in, her booking is moved to Nico without her knowing. Nico can then open the booking and read Lea's private TA note, which has the release code HOLD-2291.

**Live Demo:** ADD_YOUR_HOSTED_URL_HERE

## Steps to reproduce:

1. Run the original, unpatched application locally and open http://localhost:3000.
2. Sign in as `lea@campus.edu` / `campus123`.
3. Open http://localhost:3000/bookings/1 and see the TA note with release code HOLD-2291.
4. While still signed in as Lea, open this link:
   `http://localhost:3000/bookings/1/transfer?email=nico@campus.edu`
5. Observe that the booking disappears from Lea's "My bookings". Opening the link was enough to transfer it.
6. Sign out, then sign in as `nico@campus.edu` / `campus123`.
7. Open http://localhost:3000/bookings/1 and observe that Nico can now read Lea's private note.

**Expected behavior:** Opening a link should never cancel or transfer a booking. Only the buttons on the booking page should do that, and a transferred booking should not take the old student's private note with it.

**Observed behavior before the patch:**

![Before patch screenshot 1](ADD_SCREENSHOT_URL_HERE)

![Before patch screenshot 2](ADD_SCREENSHOT_URL_HERE)

Before the patch, opening the transfer link as Lea moved booking 1 to Nico. Nico could then see "Release code HOLD-2291" on the booking page. Opening `/bookings/2/cancel` as Lea also cancelled her other booking.

**Cause:** The routes accept GET requests, and the browser sends Lea's login cookie with any request to the site, even one started by a link on another website. The cookie is also set with `samesite=None`, so the browser doesn't hold it back for requests from other sites. The transfer only changes `student_id`, so the `private_note` stays with the booking.

## Code Examples

### Vulnerable Code (Before Patch)
```python
app.config["SESSION_COOKIE_SAMESITE"] = None
...
response.set_cookie("hold_session", g.session_token, httponly=False,
                    samesite=None, path="/", max_age=60 * 60 * 24 * 14)
...
@app.get("/bookings/<int:booking_id>/cancel")    # Unsafe: a link can cancel
@app.post("/bookings/<int:booking_id>/cancel")
...
@app.get("/bookings/<int:booking_id>/transfer")  # Unsafe: a link can transfer
@app.post("/bookings/<int:booking_id>/transfer")
@login_required
def transfer_booking(booking_id):
    email = (request.values.get("email") or "").strip().lower()  # Unsafe: reads email from the URL
    ...
    conn.execute("UPDATE bookings SET student_id = ? WHERE id = ?",
                 (other["id"], booking_id))  # Unsafe: private note goes to the new owner
```

```html
<a href="{{ url_for('cancel_booking', booking_id=booking.id) }}">Cancel this hold</a>
<form method="get" action="{{ url_for('transfer_booking', booking_id=booking.id) }}" class="stack">
```

In this version, the link `/bookings/1/transfer?email=nico@campus.edu` is a complete transfer request. When Lea opens it, her browser sends her `hold_session` cookie, so the server runs:

```sql
UPDATE bookings SET student_id = <Nico's id> WHERE id = 1
```

The booking now belongs to Nico, and the private note is still on it.

### Patched Code (After Fix)
```python
app.config["SESSION_COOKIE_SAMESITE"] = "Lax"
...
response.set_cookie("hold_session", g.session_token, httponly=False,
                    # Lax: the browser won't send the login cookie on POSTs that come from other websites.
                    samesite="Lax", path="/", max_age=60 * 60 * 24 * 14)
...
# POST only: a plain link (GET) can no longer cancel a booking.
@app.post("/bookings/<int:booking_id>/cancel")
...
# POST only: a plain link (GET) can no longer transfer a booking.
@app.post("/bookings/<int:booking_id>/transfer")
@login_required
def transfer_booking(booking_id):
    email = (request.form.get("email") or "").strip().lower()
    ...
    # The private note was written for the old student, so it doesn't go with the slot.
    conn.execute(
        "UPDATE bookings SET student_id = ?, private_note = NULL WHERE id = ?",
        (other["id"], booking_id),
    )
```

```html
<form method="post" action="{{ url_for('cancel_booking', booking_id=booking.id) }}">
  <button type="submit">Cancel this hold</button>
</form>
<form method="post" action="{{ url_for('transfer_booking', booking_id=booking.id) }}" class="stack">
```

Cancel and transfer now only accept POST, so opening a link gets "405 Method Not Allowed" and nothing changes. The transfer email is only read from the form, not the URL. Because the login cookie is now `SameSite=Lax`, the browser won't send it if another website tries to submit a hidden form to these routes. Transferring a booking also clears the private note, so the new owner can't read a note meant for someone else.

**Fix:**
- Removed the GET routes for cancel and transfer (POST only)
- Changed the cancel link and the transfer form in `booking.html` to POST forms
- Read the transfer email from `request.form` instead of `request.values`
- Set the login cookie and Flask's session cookie to `SameSite=Lax`
- Clear `private_note` when a booking is transferred

**Observed behavior after the patch:**

![After patch screenshot 1](ADD_SCREENSHOT_URL_HERE)

![After patch screenshot 2](ADD_SCREENSHOT_URL_HERE)

After the patch, opening the transfer link as Lea shows "Method Not Allowed" and the booking stays hers. Lea can still use the Transfer button on the booking page, and when she does, Nico gets the slot but not the private note.

## Exact test requests

Open these while signed in as Lea.

**Transfer by link (expected after patch: 405, booking stays with Lea):**
```
http://localhost:3000/bookings/1/transfer?email=nico@campus.edu
```

**Cancel by link (expected after patch: 405, booking stays with Lea):**
```
http://localhost:3000/bookings/2/cancel
```

**Attack from another website:** I saved this page on a different site (`http://127.0.0.1:8099/post.html`) and opened it while Lea was signed in. After the patch, the browser does not send Lea's cookie with it, so nothing is transferred.
```html
<form id="f" method="post" action="http://localhost:3000/bookings/1/transfer">
  <input name="email" value="nico@campus.edu">
</form>
<script>document.getElementById("f").submit();</script>
```

## Hosted testing

ADD_NOTES_FROM_TESTING_THE_HOSTED_SITE_HERE

## Normal functionality checks:

| Test | Actual result |
|---|---|
| Transfer by link | 405 Method Not Allowed; booking stays with Lea. |
| Cancel by link | 405 Method Not Allowed; booking stays with Lea. |
| Hidden form on another website | Lea's cookie is not sent; booking stays with Lea. |
| Transfer with the button | Booking moves to Nico; the private note is removed. |
| Cancel with the button | Booking is cancelled. |
| Hold an open slot | Slot shows up in My bookings. |
| TA posts a new slot | Slot shows up on the board. |
| Register, sign in, sign out | All work; after signing out, My bookings asks you to sign in. |

## Summary

The booking transfer CSRF in Hold has been patched. Cancel and transfer can no longer be triggered by a link, the login cookie is no longer sent on form posts from other websites, and private notes stay with the student they were written for.

**Key improvements:**
- Cancel and transfer only accept POST from the buttons on the booking page
- The transfer email can't be passed in the URL
- The login cookie uses `SameSite=Lax`
- Private TA notes are cleared when a booking changes owner
- Booking, cancelling, transferring and posting slots still work normally

**Other issues noticed (not patched):**
- The "Device handoff" link on My bookings puts the session token in the URL (`?sid=...`). Anyone who gets that link is logged in as you.
- The login cookie is not `HttpOnly`, so JavaScript on the page can read it.
- The app falls back to a hard-coded secret key (`officehours-dev-secret`) if `SECRET_KEY` isn't set.

**Verification status:**

I ran the original and patched versions in Docker and tested them with the requests above, including the hidden-form page from another site in Edge. All eight checks on the patched version matched what was expected.
