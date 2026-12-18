# INSYDE STUDIO – Mobile Landing Page

A static landing page (HTML + CSS + JavaScript). No frameworks, no build step, no installation.

## Folder contents
```
index.html                      <- the page
assets/insyde-studio-logo.png   <- official logo, unmodified
assets/fonts/                   <- Montserrat 400, 500, 600, 700 (self-hosted)
README.md
```
Keep `index.html` and the `assets` folder together.

## Publish free on Netlify (drag and drop)
1. Unzip `insyde-studio-landing.zip`. You will get a folder called `insyde-studio-landing`.
2. Go to https://app.netlify.com/drop and sign up or log in (free).
3. Drag the whole `insyde-studio-landing` folder onto the page.
4. Netlify publishes it in seconds and gives you a link like `https://random-name.netlify.app`.
5. Open **Site configuration > Change site name** to choose something tidy, such as `insyde-studio.netlify.app`.
6. Open the link on your phone and check all three buttons.

## Make the QR code
Paste your final Netlify link into any free QR generator (for example https://www.qr-code-generator.com) and download the code for print.
Tip: if you later add your own domain (Netlify > Domain management), QR codes made from that domain will keep working even if the hosting changes.

## Updating the page
Edit `index.html` (links are the three `href` values), then in Netlify open **Deploys** and drag the folder in again.
