HMIS Physical Verification Tool - Android app (installable web app, works offline)

HOW TO INSTALL ON AN ANDROID PHONE
1. Upload ALL files and folders in this package (index.html, manifest.webmanifest, sw.js, icons/, lib/) to a web host that uses HTTPS,
   for example a GitHub repository with GitHub Pages turned on (Settings > Pages > Deploy from branch > main / root).
2. Open the page link once in Chrome on the phone while online (the app saves itself for offline use during this first visit).
3. Chrome menu (three dots) > "Install app" / "Add to Home screen". The tool then opens full screen from its own icon, even without internet.

USING IT
- Select district, format type, facility, month; tick up to 10 data items; enter physical register values; Review; Generate Verification Report (PDF).
- Verification history is stored on the phone (browser storage). Use Export (Excel / JSON backup) regularly; Import restores records.
- Data loaded: HMIS Apr-Oct 2026 (as on 30 Nov 2026). To update, replace index.html with the refreshed file and change the version name
  in sw.js (pv-tool-v1 -> pv-tool-v2) so phones pick up the new data.

REAL .APK / PLAY STORE FILE (optional)
Open https://www.pwabuilder.com , paste the hosted page link, choose Android and download the generated package.

Internal monitoring tool only - not an official source of data. Cross-verify with the HMIS Portal.
