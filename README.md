# Tyler’s Welding website

Static website for Tyler’s Welding, kept separate from the private job-tracking app.

## Preview locally

Open `index.html` in a browser. The project gallery, category filters and photo galleries work without a build step or external service.

## Cloudflare Pages with GitHub

- Create a **separate private repository** named `tylers-welding-website`.
- Add the files in this folder to the repository; do not use the job-tracker repository.
- In Cloudflare, choose **Workers & Pages → Create application → Pages → Connect to Git** and select only this repository.
- Use the `main` branch, leave the build command blank, and set the build output directory to `.`.
- After the first deployment, attach `tylerswelding.com` under the Pages project's Custom domains.

## Before public launch

- Replace the Alex portrait placeholder with a photo Alex is happy to publish. Put the optimized image in `assets/` and update the About section in `index.html`.
- Add the public phone number and email address in the contact section. The current version intentionally does not publish a contact detail or send form submissions.
- Confirm project/client names and photo permissions before publishing the gallery.
- Check that the Cloudflare DNS zone includes the business email's MX and sender-authentication records after the nameserver change.

No job tracker data, job numbers, invoices, or customer records are included in this website.
