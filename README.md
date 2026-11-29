# Online Shop (Firebase)

## Included
- Single-page mobile-friendly storefront (`index.html`)
- Firebase email/password sign up, login, password-reset email
- Cart and checkout form; order records saved to Firestore
- Admin view for order management and product CRUD
- Demo product generator (240 products) available to admins
- Firestore security rules

## Setup
1. In Firebase Console for project `online-shop-c6f0c`, enable **Authentication > Email/Password**.
2. Create a **Firestore Database**.
3. Deploy rules: `firebase deploy --only firestore:rules`
4. Firebase Console > Authentication: create your own account using the storefront.
5. To grant admin securely, install Firebase CLI and use a trusted Admin SDK environment (not the website). In a local Node project with `firebase-admin` installed, run this script using credentials authorized for the project:

```js
// grant-admin.cjs - run only in trusted environment; never deploy this file
const admin = require('firebase-admin');
admin.initializeApp({ credential: admin.credential.applicationDefault() });
(async () => {
  const email = process.argv[2];
  if (!email) throw new Error('Usage: node grant-admin.cjs YOUR_EMAIL');
  const user = await admin.auth().getUserByEmail(email);
  await admin.auth().setCustomUserClaims(user.uid, { admin: true });
  console.log('Admin claim granted. Sign out and sign back in to refresh the token.');
  process.exit(0);
})();
```

Use Google Cloud's Application Default Credentials or a secure service account setup for this script. Keep service account keys private.

6. Deploy Hosting: `firebase deploy --only hosting`
7. Once you sign in as admin, open **Admin Panel** and click **২০০+ Demo products যোগ করুন** to add 240 demo items. Product image links are demonstration stock images.

## Important security notes
- Admin privileges are based on a Firebase custom claim (`admin: true`), not on a client-editable Firestore profile field.
- The Firebase web API key is an identifier for your Firebase project, not a secret. Security must be enforced by rules.
- Before launch, set Firebase Authentication authorized domains, review rules, configure billing/quotas, test orders, and consider adding rate limiting / abuse protection.
- Password reset is handled by Firebase Authentication email; configure the email templates and domain.
