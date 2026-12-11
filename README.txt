AL MUSTAWA ERP - DEPLOYMENT AND SYNC GUIDE  (replaces the old README)

FILES IN THE GITHUB REPOSITORY (all at the top level)
  index.html            the system (with live cloud sync)
  sw.js                 offline helper  (UPDATED: version v4)
  manifest.webmanifest, icon-192.png, icon-512.png, .nojekyll   unchanged

HOW DATA WORKS (read this once)
  - index.html contains the original data up to 3 Nov 2026. Everyone sees that.
  - Everything entered after that is saved ONLY inside the browser that entered it.
    Another computer cannot see it until Cloud Sync is connected.
  - With Cloud Sync connected, every add / edit / delete is sent to your Firebase
    database and appears on all connected computers within about 20 seconds.
    Accounts and passwords are synced too.

ONE-TIME FIREBASE SETUP  (only if not done yet; the same steps are in Settings > Cloud)
  1. console.firebase.google.com -> create a project.
  2. Build > Authentication > Get started > enable Email/Password > Users > Add user.
     This is ONE shared "sync login" used by every computer. Keep its password safe.
  3. Build > Realtime Database > Create database. Copy its URL.
  4. Realtime Database > Rules: paste the rules shown in Settings > Cloud, press Publish.
     Never use "test mode" rules - your data would be public.
  5. Project settings (gear) > Your apps > Web app > copy the apiKey.

STEP 1 - CONNECT THE COMPUTER THAT HAS THE LATEST DATA  (always first!)
  a. Open the site on that computer, in the SAME browser that was always used.
     Do not use a private/incognito window. Do not clear browser data.
  b. Press Ctrl+Shift+R once so the newest version loads.
  c. Settings > Backup / Restore > "Download my changes (backup)". Keep that file safe.
  d. Sign in as administrator > Settings > "Cloud Backup & Live Sync" > enter API Key,
     Database URL, sync-login email and password > Connect.
  e. Wait until it says "last synced". The top bar then shows "Synced <time>".
     Do NOT go to step 2 before this shows.

STEP 2 - CONNECT EVERY OTHER COMPUTER
  a. Open the same web address. On the sign-in screen click
     "Already use this ERP on another device? Connect to your cloud data".
  b. Enter the same API Key, Database URL, sync-login email and password > Connect.
  c. Accounts and all records download. Then sign in with the normal ERP username
     and password.
  (If the screen asks you to "Create admin account" and you skip the link above,
   that computer gets its own separate account - always use the link.)

DAILY USE
  - Top bar: "Synced 10:42" = fine. "Updates waiting" = new data from another computer
    will appear as soon as you close the open form. Click the text to sync at once.
  - "Sync problem" = usually no internet or a wrong password. Check Settings > Cloud.
  - Use ONE web address everywhere. A different address (for example a new domain)
    is a new, empty browser storage - connect it with Step 2.

IMPORTANT RULES
  - Do NOT re-bake data into index.html any more (the old "send JSON, merge, upload new
    index.html" routine). With sync on, that would misalign records. To update the
    software itself, replace index.html and keep using sync.
  - "Discard all local changes" now also removes data from the cloud and from all other
    computers. Sync pauses and asks before removing more than 20 records.
  - Keep regular backups: Settings > "Export full merged data (JSON)" and the Excel export.

PRIVACY WARNING
  GitHub Pages is PUBLIC. index.html contains clients, balances and salaries up to
  3 Nov, and anyone with the link can read them from the page source. The login screen
  does not protect that data. For a real customer, move the site to private hosting,
  or ask for a version that keeps all data only in the private cloud database.
