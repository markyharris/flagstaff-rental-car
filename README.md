# Flagstaff Rental Car — website

Static replacement for the Wix site at flagstaffrentalcar.com,
hosted free on GitHub Pages and maintained by Buster (like the
FlareBuddy site). One page: About, Locations, Vehicles,
Why Rent With Us, Contact. Reservations are phone-only:
(928) 233-4245.

## Before the DNS switch (TODO)

1. Upload the four photos in `assets/` (downloaded from the Wix
   site Dec 19, 2026) to this repo's `assets/` folder via the
   GitHub web upload (push-files is text-only), then change the
   image addresses in index.html from static.wixstatic.com back
   to `assets/...`. Until then the page borrows the images from
   Wix's CDN, which stays up while the Wix plan is active.
2. Contact form: index.html's form points at a placeholder
   Formspree endpoint. Set up the free Formspree form for
   rentals@flagstaffrentalcar.com and replace
   REPLACE_WITH_FORM_ID — or remove the form.
3. Add the CNAME file (flagstaffrentalcar.com) only when the
   DNS records at Wix are being repointed, then cancel the Wix
   Premium plan (renewal was Jan 17, 2027, $667.05/2yr). Keep
   the domain registration itself paid. Email is Google
   Workspace and is not affected.
