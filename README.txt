DORADO APP PACKAGE
==================
Files: index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png

1) Put the app online (free, takes 2 minutes)
   - Netlify: go to app.netlify.com/drop and drag this whole folder in. You get an https link.
   - Or GitHub Pages / Firebase Hosting / Cloudflare Pages.
   The link MUST be https for the app to install.

2) Install on a phone
   - Android (Chrome): open the link -> tap "Install Dorado app" (or menu -> Install app).
   - iPhone (Safari): Share -> Add to Home Screen.

3) Play Store APK (optional)
   - Go to pwabuilder.com, paste your https link, choose Android, download the package.

IMPORTANT
   - Outside Claude there is no shared database. Orders, products, reviews and logins stay
     inside each phone's own browser. For a real multi-user shop you need a backend
     (for example Firebase or Supabase) and, for OTP, an SMS/email service.
