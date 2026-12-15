# User Data Form

A small static HTML/CSS form that collects contact and profile details and submits them to a Google Apps Script web app.

## Fields

- Email address
- LinkedIn profile URL
- Phone number
- GitHub username
- Password

The form is implemented in `index.html`; its visual styling is in `style.css`.

## Run locally

1. Clone or download this repository.
2. Keep `index.html`, `style.css`, and `profile.jpg` in the same directory.
3. Open `index.html` in a browser.
4. To test submission, configure the Google Apps Script endpoint in the `fetch()` call in `index.html`.

## Important privacy and security warning

The current form sends every field—including the password field—as JSON to the configured Google Apps Script endpoint. The repository does not include the Apps Script implementation, so its storage, access controls, and retention behavior cannot be verified here.

- **Do not enter a real password or other sensitive information.**
- Do not use this form for real account registration or authentication.
- Before collecting real user data, remove the password field or implement authentication with a properly designed backend, HTTPS, access controls, and a documented privacy policy.
- Review the Apps Script deployment permissions and data-handling behavior before sharing the form.

## Current limitations

- The submission endpoint is configured directly in the client-side JavaScript.
- The form expects a JSON response; the endpoint's response format is not included in this repository.
- Submission success and failure are currently reported with browser alerts.

This project is a learning/demo form, not a production-ready data collection service.
