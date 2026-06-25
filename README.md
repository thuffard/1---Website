# Deploy the Member Directory to Firebase Hosting

This folder is ready to deploy. The whole database is the single file in `public/index.html`.

## One-time setup (if you haven't used Firebase CLI before)
1. Install the CLI:  `npm install -g firebase-tools`
2. Sign in:          `firebase login`

## Deploy
From inside this `firebase-deploy/` folder, run:

    firebase use --add        # pick (or create) your Firebase project, give it an alias
    firebase deploy

That's it. The CLI prints your live URL, e.g.:
    https://YOUR-PROJECT.web.app
    https://YOUR-PROJECT.firebaseapp.com

Share that URL with your group.

## Updating the data later
When the directory is regenerated, replace `public/index.html` with the new
file (keep the name `index.html`) and run `firebase deploy` again.
The URL stays the same.

## Restricting who can see it (optional)
Public Firebase Hosting URLs are viewable by anyone with the link. If you want
real access control (sign-in required), that needs Firebase Authentication +
a small gate in the page — ask and I can set that up.
