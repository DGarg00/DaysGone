# DaysGone setup

## 1. Firebase (stores accounts and collections)
1. At console.firebase.google.com, create a project on the free Spark plan.
2. Authentication > Sign-in method: enable **Email/Password**.
3. Firestore Database: create it (production mode), open **Rules**, paste the rules below and Publish.
4. Project settings > Your apps > Web: copy `apiKey`, `authDomain`, `projectId`, `appId` into `index.html`.

## 2. TMDB (posters)
Create an account at themoviedb.org, go to Settings > API, and paste the **API Key** into `TMDB_KEY`.

## 3. GitHub Pages
1. Create a public repository named `daysgone` and upload `index.html`.
2. Settings > Pages > Deploy from a branch > `main` / root.
3. Your site: `https://YOUR-USERNAME.github.io/daysgone/`
4. In Firebase: Authentication > Settings > Authorized domains, add `YOUR-USERNAME.github.io`.

## 4. Make yourself admin
1. Open your site and create your account.
2. In Firebase Authentication, copy your **User UID**.
3. In Firestore, create a collection `admins` with a document whose ID is that UID (add any field, e.g. `ok: true`).
4. Reload. The Admin button appears and asks for your password.

## Firestore rules
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function uid() { return request.auth.uid; }
    function isAdmin() { return request.auth != null && exists(/databases/$(database)/documents/admins/$(uid())); }
    function notBanned() { return request.auth != null && !exists(/databases/$(database)/documents/banned/$(uid())); }
    function member() { return notBanned() && exists(/databases/$(database)/documents/users/$(uid())); }
    function ownReactionOnly() {
      return request.resource.data.reactions.diff(resource.data.reactions).affectedKeys().hasOnly([uid()]);
    }

    match /admins/{id} { allow read: if request.auth != null && uid() == id; }
    match /banned/{id} { allow read, write: if isAdmin(); }
    match /users/{id} {
      allow read: if true;
      allow create, update: if isAdmin() || (notBanned() && uid() == id);
      allow delete: if isAdmin();
    }
    match /movies/{id} {
      allow read: if true;
      allow create: if isAdmin() || (member() && request.resource.data.owner == uid());
      allow update: if isAdmin() || (member() && ownReactionOnly() && (
        (resource.data.owner == uid() && request.resource.data.owner == uid()) ||
        request.resource.data.diff(resource.data).affectedKeys().hasOnly(['reactions'])));
      allow delete: if isAdmin() || (member() && resource.data.owner == uid());
    }
  }
}
```

## Good to know
- The Firebase config and TMDB key are visible in a public site. The rules above are what protect your data.
- Anyone can view collections. Anyone with the link can also create an account.
- "Delete user" removes their profile and titles and blocks that account. To erase the login itself, delete it in Firebase Authentication.
- Forgotten passwords can't be emailed, because logins use usernames. Delete the account in Firebase and create a new one (the old titles stay under the old profile until you delete it).
- If poster search fails on some Indian networks, TMDB may be blocked by the provider. Try another network or DNS such as 1.1.1.1.
