# McKenzie Customs — Web Design Studio

McKenzie Customs creates high-quality, responsive websites and pages for businesses.

## What we do
- Custom business websites
- Landing pages
- Website redesigns and front-end refreshes
- Responsive layouts and polished user experiences

## What we don't do
Our work focuses on front-end website design and pages. We do not provide backend development, databases, server administration, or hosting infrastructure.

## Project structure
- `index.html` — complete responsive one-page website
- `about.html`, `services.html`, `contact.html` — compatibility redirects into the matching sections of the homepage
- `CNAME` — existing custom-domain configuration (preserved)

## Run locally
Open `index.html` in a modern browser. The site uses plain HTML, CSS, and JavaScript with no build step or backend.

## Contact form
The contact form submits to FormSubmit's AJAX endpoint and sends inquiries to `jwilliam6000@gmail.com`. The recipient must complete FormSubmit's one-time email activation before submissions can be delivered. The page displays a success message only when FormSubmit explicitly reports success; otherwise it shows an error and the direct email address.
