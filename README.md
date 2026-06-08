# Trackpol East Africa websites

This project contains a shared gateway and two separate country websites.

## Pages

- `index.html`: country selection gateway
- `kenya/index.html`: Trackpol Kenya website
- `tanzania/index.html`: Trackpol Tanzania website
- `styles.css`: gateway visual system
- `kenya/styles.css` and `kenya/country-site.js`: standalone Kenya assets
- `tanzania/styles.css` and `tanzania/country-site.js`: standalone Tanzania assets

## Local preview

Open the following files directly or serve the project with any static server:

- Gateway: `index.html`
- Kenya: `kenya/index.html`
- Tanzania: `tanzania/index.html`

The gateway uses explicit `index.html` links so country selection also works
when the project is opened directly from the filesystem.

## Recommended domain deployment

Deploy the contents of `kenya/` as the root of `trackpol.co.ke`.

Deploy the contents of `tanzania/` as the root of `trackpol.co.tz`.

The public Trackpol East Africa landing domain can use `index.html` as a gateway.
On separate production hosts, update the `Change country` links to the public
gateway or directly to the other country domain.

## Country-specific content

The Tanzania site contains the supplied Dar es Salaam address, phone number,
email address and Tanzania client names. Tanzania-specific clients are not shown
on the Kenya site.

The Kenya email and office currently use the preliminary values from the first
site draft. Confirm the complete Kenya address, phone number, email, client list,
pricing language and any jurisdiction-specific legal wording before launch.

## Contact forms

Each form opens the visitor's email application with a pre-filled enquiry sent
to that country's configured email address. A server-side form endpoint can
replace this behaviour later.
