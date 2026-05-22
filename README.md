# CHARK.CO Agency Node.js Booking Site

This version uses your HTML/CSS/JS frontend plus a Node.js Vercel serverless function that emails booking inquiries to `kcharnae1@gmail.com`.

## Files
- `index.html` — your website
- `api/booking.js` — Node.js backend endpoint for booking submissions
- `package.json` — project dependencies
- `.env.example` — environment variable template

## Deploy to Vercel
1. Upload this folder to a GitHub repository or drag/drop it into Vercel.
2. In Vercel, go to Project Settings > Environment Variables.
3. Add:
   - `GMAIL_USER` = the Gmail account you want to send from
   - `GMAIL_APP_PASSWORD` = Gmail app password, not your normal Gmail password
   - `TO_EMAIL` = `kcharnae1@gmail.com`
4. Redeploy the project.
5. Test the form on your live Vercel URL.

## Gmail app password note
You usually need 2-step verification turned on in your Google account before Google lets you create an app password.
