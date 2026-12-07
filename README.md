# One-Click Location Sharing (GitHub Pages + Firebase)

A fully static project you can host for free on GitHub Pages. It asks the
visitor for permission and, if they allow it, saves their location to a
Firebase Firestore database that you can view in `viewer.html`.

**Important:** location is only captured if the visitor explicitly taps
"Share Location" AND approves their browser's permission prompt. There is
no way to bypass that — it's an OS/browser security rule.

---

## 1. Create a free Firebase project

1. Go to https://console.firebase.google.com and create a new project
   (free "Spark" plan is enough).
2. In the project, go to **Build → Firestore Database → Create database**
   (start in test mode for development).
3. Go to **Project settings → General → Your apps → Web app (</>)**,
   register an app, and copy the `firebaseConfig` object it gives you.
4. Paste that config into **both** `index.html` and `viewer.html`,
   replacing the placeholder `YOUR_API_KEY`, etc.

## 2. Lock down Firestore rules (important before going live)

In test mode, anyone can read/write your database. Before sharing the
link publicly, go to **Firestore → Rules** and use something like:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /locations/{doc} {
      allow create: if true;   // anyone can submit a location
      allow read: if false;    // nobody can read via the client SDK
    }
  }
}
```

Then view submissions only through the Firebase Console itself
(Firestore Database tab) instead of `viewer.html`, or add proper
authentication to `viewer.html` if you want a hosted admin view.

## 3. Push to GitHub Pages

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

Then in your GitHub repo: **Settings → Pages → Source → Deploy from
branch → main → / (root)**. Your site will be live at:

```
https://<your-username>.github.io/<repo-name>/
```

## 4. Send the link

Share a link like:

```
https://<your-username>.github.io/<repo-name>/?session=friend1
```

The `session` query param is just a label so you know who submitted
which location — give each person a different link if you're tracking
multiple people.

## Files

- `index.html` — the page the recipient opens and taps "Share Location"
- `viewer.html` — a simple table to see submitted locations (dev/testing only — see rules note above)
- `README.md` — this file

## Ethical/legal note

Only send this link to people who know what it's for and are choosing
to share their location with you. Using this to track someone without
their knowledge or consent is illegal in most places (stalking/privacy
laws) regardless of the technology used.
