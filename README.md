# Our Picture Stage — isolated classroom copy

This folder is a separate copy of the 35-stage Picture Stage app. Its Firebase project ID and teacher UID are placeholders. The existing Picture Stage files and Firebase project are not modified by this copy.

## Services

- **GitHub Pages** serves the static website.
- **Firebase Authentication** signs in the host and gives guests temporary anonymous accounts.
- **Cloud Firestore** stores stage pictures, stage settings, guest links, and the one-guest-per-stage claim.
- **Firebase Storage** stores guest-uploaded PNG, JPEG, and WebP pictures (up to 5 MB each).

## Firebase setup

1. Create a separate Firebase project and register a Web app.
2. Enable **Authentication → Email/Password** and **Anonymous** sign-in.
3. Create a Cloud Firestore database.
4. Add the Web app values, including `storageBucket`, to `firebase-config.js` and replace the project ID in `.firebaserc`.
5. Create the teacher account. Put its Authentication UID in `firebase-config.js`, `firestore.rules`, and `storage.rules`.
6. Add `ayeenalt.github.io` (and any local development domain) to **Authentication → Settings → Authorized domains**.
7. Publish the copied Firestore and Storage rules. From this folder, the Firebase CLI command is `firebase deploy --only firestore,storage --project YOUR_NEW_PROJECT_ID`. Storage rules read the stage claim in Firestore, so approve Firebase's prompt to connect the rules to Firestore.

**Storage billing:** Firebase currently requires the project to use the Blaze pay-as-you-go plan to provision/use Cloud Storage. No-cost usage quotas may apply, but the plan links a billing account. The project owner should review current pricing and have the responsible adult account owner decide whether to enable it before creating a Storage bucket.

## Publish the website

Make `ayeenalt/picture-stage-duplicate` **Public** for GitHub Pages on GitHub Free, then upload the contents of this folder to the repository root. Open **Settings → Pages** and choose the `main` branch and `/ (root)` as the source. The Pages website is public. Keep student data in Firebase and protect it with the supplied Auth, Firestore, and Storage rules; do not put credentials or private student information in the repository.

## Access behavior

- The teacher can open and manage all 35 stages, see which stages have a guest, edit or remove pictures, change stage names/access, and end class.
- **End class & sign out** closes guest access and clears all pictures from the 35 guest stages, including uploaded image files when Storage is available. The teacher is warned before this permanent deletion; any uploaded files that could not be deleted are reported.
- Each stage admits one guest at a time. A guest can leave to release the stage immediately; otherwise, the claim renews while active and expires after five minutes without a heartbeat. The guest identity persists in the same browser so the guest can return after a reload; another guest still cannot enter while the claim is active.
- The host chooses a local clock expiry time when creating a unique link. Its QR code represents that URL. Expiry shows an **Expired Link** screen; **End class & sign out** closes all stages and invalidates their guest sessions.
- Guests can move, resize, and delete their own pictures and upload a replacement or another picture. Uploaded files live in Firebase Storage; stage picture records and progress live in Firestore.
