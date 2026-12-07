# Turn on syncing across devices

The app keeps a password lock and encrypts everything with that password
before it leaves the device. To sync between phones and laptops it needs a
free Google Firebase database. Setup takes about 5 minutes and only has to be
done once.

## 1. Create the Firebase project

1. Go to https://console.firebase.google.com and sign in with a Google account.
2. Click **Create a project**, name it (e.g. `our-money`), and finish the steps.
   Google Analytics is not needed.
3. In the left menu open **Build → Firestore Database → Create database**.
   Pick a location near you (e.g. `asia-southeast1`) and choose **production mode**.

## 2. Set the database rules

In Firestore, open the **Rules** tab, replace everything with this, and click
**Publish**:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /money-vault/{doc} {
      allow read, write: if true;
    }
  }
}
```

Everything stored there is encrypted with your password, so someone without
the password only sees scrambled data.

## 3. Get the web config

1. Click the gear icon → **Project settings**.
2. Under **Your apps**, click the **</>** (Web) icon, give it a nickname, and
   register it (Hosting is not needed).
3. Copy the `firebaseConfig` object it shows. It looks like:

```js
{
  apiKey: "AIza...",
  authDomain: "our-money.firebaseapp.com",
  projectId: "our-money",
  storageBucket: "our-money.appspot.com",
  messagingSenderId: "1234567890",
  appId: "1:1234567890:web:abc123"
}
```

These values are not secret; they only say which database to use.

## 4. Put it in the app

In `index.html`, near the top, replace

```js
window.MONEY_FIREBASE = null;
```

with

```js
window.MONEY_FIREBASE = { apiKey: "...", authDomain: "...", projectId: "...", storageBucket: "...", messagingSenderId: "...", appId: "..." };
```

(or send the config to Claude and it will do it). Once that's published, the
first person to open the link creates the password, and every other device
uses the same one.
