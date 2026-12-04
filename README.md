# Shayo Mitchelle Wambui - Booking Website

Single-file static site (index.html). No build step.

## Edit your details
Open index.html and find the CONFIG object near the bottom: set your WhatsApp number (country code, no +), email, skills and tools. Replace the portrait placeholder in the About section with an <img> tag.

## Booking form
The form opens WhatsApp with the booking details pre-filled. To use Formspree instead, replace the setTimeout block in the submit handler with a fetch() POST to your Formspree endpoint.

## Deploy
Drag the folder onto Netlify Drop (app.netlify.com/drop) or run `vercel` in this folder.
