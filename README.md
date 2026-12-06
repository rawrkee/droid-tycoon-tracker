# Droid Tycoon Tracker - iOS app (Capacitor)

This wraps https://bigbigdroid.pages.dev in a native iOS shell so you can put it on TestFlight.
The app loads your live site, so every time you push a site update to GitHub the app gets it too
(no new App Store build needed). Cloud Sync works because the app uses your site's own address.

## What you need
- A Mac with Xcode (free from the Mac App Store) and Node.js (https://nodejs.org)
- An Apple Developer Program membership ($99/year) - required for TestFlight
- Not a Mac? A cloud build service (Codemagic, Expo EAS) can run steps 1-3 and the archive for you.

## Steps
1. In this folder run:  npm install
2. Run:  npx cap add ios
3. Run:  npx cap sync ios   then   npx cap open ios   (opens Xcode)
4. In Xcode: click the "App" project > Signing & Capabilities > pick your Team,
   and set the Bundle Identifier (must be unique, e.g. com.yourname.droidtracker;
   if you change it, also change appId in capacitor.config.json).
5. App icon: in Xcode open App > Assets > AppIcon and drag in app-icon-1024.png.
6. Product > Archive > Distribute App > App Store Connect > Upload.
7. In App Store Connect (appstoreconnect.apple.com) > your app > TestFlight, add yourself
   (and friends, up to 10,000 by public link) as testers. Install via the TestFlight app.

## Good to know
- TestFlight builds expire after 90 days; upload a fresh archive before then.
- Alarms (Stellar / Mythic / Kyber / chips) only fire while the app is open on iOS.
- Saved progress in the app is separate from Safari - use Cloud Sync (Save in one, Load in the other).
- The Fortnite and Star Wars names/art belong to other companies, which may matter for a public
  App Store release. TestFlight for yourself and friends is fine.
