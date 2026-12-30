# Caps & Herbs Firebase setup

The existing storefront now has a Firebase configuration file and uses Firestore snapshot listeners for live product and shop-setting updates across devices.

1. Create/select a Firebase project at https://console.firebase.google.com/.
2. Register a Web App and copy its config into firebase-config.js.
3. In Firebase Authentication → Sign-in method, enable **Anonymous** sign-in.
4. Create a Cloud Firestore database.
5. Publish firestore.rules in Firestore → Rules.
6. Deploy the repository to GitHub Pages or another HTTPS static host.

The current admin panel password is a client-side legacy login and is not secure. Firestore rules only require an authenticated Firebase session; anonymous sign-in is enabled by this starter. Before public production use, replace the legacy admin login with Firebase Authentication and admin-only authorization/custom claims. Do not put service-account private keys in this repository.

Without the real project config, the app intentionally stays in Local Fallback mode.