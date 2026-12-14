# Security Assessment Report — NileCare (sanitized)

## Executive summary
The assessment found five issues, from medium to critical, affecting data integrity, authentication, and user and admin permissions.

## 1. Improper input validation and negative IDs — Medium
The server accepted appointment bookings with implausible far-future dates and negative doctor IDs.
**Fix:** validate dates, IDs and ranges on the server before writing to the database.

## 2. Stored XSS in reviews and booking notes — High
Script content entered in review and booking-note fields was stored and rendered without output encoding.
**Fix:** context-aware output encoding, input sanitization, and a Content Security Policy.

## 3. Token and session data exfiltration — High
Using finding 2, injected script read a token from the application and sent it to a tester-controlled server.
**Fix:** fix the XSS, keep session tokens out of script-readable responses (HttpOnly cookies), and restrict outbound connections with CSP.

## 4. `null` Origin and Referer accepted — Medium
Requests carrying a `null` Origin and Referer received `200 OK`, indicating weak origin checks.
Note: a 200 response alone does not show cross-origin data exposure; that would need checking the CORS response headers.
**Fix:** allow only the application's own origins on sensitive and state-changing requests.

## 5. Admin account takeover — Critical
A flaw in the password reset / change mechanism allowed the administrator's password to be changed without knowing the old one, giving full dashboard access.
**Fix:** single-use, short-lived reset tokens sent by email, current-password confirmation on change, and 2FA.
