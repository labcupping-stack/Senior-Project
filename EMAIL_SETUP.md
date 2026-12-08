# Email Configuration Setup Guide

The backend sends invitation emails through SendGrid using `@sendgrid/mail`.
Configure these settings on the backend service, not just the frontend service.
Gmail app passwords, Nodemailer, `EMAIL_SERVICE`, and `NODEMAILER_EMAIL` are
not used by the current invitation email implementation.

## Configure SendGrid

1. Sign in to [SendGrid](https://app.sendgrid.com/).
2. Under Settings > Sender Authentication, verify the sender email address or
   authenticate its domain. The address used for `EMAIL_FROM` must be authorized
   by the same SendGrid account as the API key.
3. Under Settings > API Keys, create a key with Mail Send permission. Copy the
   complete key when it is displayed; SendGrid only shows it once.
4. In the Render dashboard, open the backend service and select Environment.
   Set the following values:

   ```text
   SENDGRID_API_KEY=your-complete-sendgrid-api-key
   EMAIL_FROM=your-verified-sender@example.com
   APP_URL=https://your-frontend.example.com
   ```

5. Save the environment changes and deploy or restart the backend so it uses
   the new values. Keep the API key private; never commit it or share it in
   logs or chat.

`SENDGRID_API_KEY` is required for sending email. Without it, the backend skips
the send. `EMAIL_FROM` defaults to `noreply@cuppinghub.com`, which must be a
verified sender to work. For the user-creation invitation, `APP_URL` supplies
the login link and defaults to `http://localhost:3000`; set it to the public
frontend URL in production.

## Test An Invitation

1. Create a test user from the admin panel after the backend deploy completes.
2. Check the backend service logs for `Email sent successfully via SendGrid`.
   This means SendGrid accepted the request, not that the email reached the
   inbox. Check SendGrid Email Activity and the recipient's spam folder if
   the message does not arrive.
3. Confirm that the login link points to the frontend and that the user can
   sign in.

The backend creates the user before attempting delivery. Email failures are
non-blocking, so a successful user-creation response does not guarantee the
invitation was sent. Check whether the user already exists before retrying
creation; use the application's password recovery process when appropriate.
Invitation emails currently include the supplied password, so recipients
should change it after signing in.

## Troubleshooting

### Unauthorized

The log `SENDGRID_API_KEY: ***SET***` only confirms that a value is present;
it does not validate the key. Check that the backend service has the complete,
current SendGrid API key, without accidental quotes or whitespace, and that
the key has Mail Send permission. If needed, create a new key, update the
backend environment, and redeploy. Check SendGrid account status or access
restrictions if the new key is still rejected.

### Sender Not Verified

Verify `EMAIL_FROM` in SendGrid Sender Authentication, or use an address on
an authenticated domain. It must match an identity authorized by the account
associated with the API key.

### Email Skipped

The backend logs `SENDGRID_API_KEY not configured` when the variable is absent.
Set it on the backend service and redeploy.

### Accepted But Not Delivered

Review SendGrid Email Activity, recipient suppression lists, and the spam
folder. For a custom sending domain, configure SPF and DKIM as directed by
SendGrid.

For more information, see the [SendGrid API key guide](https://www.twilio.com/docs/sendgrid/ui/account-and-settings/api-keys)
and [Mail Send API documentation](https://www.twilio.com/docs/sendgrid/api-reference/mail-send/mail-send).