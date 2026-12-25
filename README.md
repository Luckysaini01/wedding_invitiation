# Aarav & Priya Wedding Invitation

A single-page wedding invitation for Aarav and Priya, with event details, a photo gallery, language options, and an RSVP form.

## Run locally

Open `invite.html` in a browser. The RSVP form stores responses in that browser's local storage. Entries do not sync between visitors or devices. The WhatsApp buttons open a message to the couple at `+91 9719007099`.

## Deploy with GitHub Pages

The GitHub Actions workflow in `.github/workflows/pages.yml` publishes the invitation whenever a commit is pushed to `main`. It copies `invite.html` to the site's `index.html`, so the invitation opens at the site root.

After the first workflow run succeeds, the site will be available at:

`https://luckysaini01.github.io/wedding_invitiation/`

If Pages is not enabled for the repository yet, open **Settings → Pages** and select **GitHub Actions** as the build and deployment source.
