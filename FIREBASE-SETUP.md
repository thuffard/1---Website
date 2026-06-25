# Connect the Member Directory to Firebase

You only have to do this once. It takes ~5 minutes.

## 1. Create (or pick) a Firebase project
- Go to https://console.firebase.google.com
- "Add project" (or use an existing one). You can skip Google Analytics.

## 2. Create the Firestore database
- In the left sidebar: **Build → Firestore Database → Create database**
- Start in **production mode** (we'll set rules below)
- Pick a location close to you (e.g. `us-east1`). Click Enable.

## 3. Register a Web App and copy the config
- Project Overview (gear icon) → **Project settings**
- Scroll to "Your apps" → click the **</> (Web)** icon
- Give it a nickname (e.g. "Directory"), register the app
- Firebase shows a `firebaseConfig = { ... }` block. **Copy that whole object** and send it to me.
  It looks like:

      const firebaseConfig = {
        apiKey: "AIza………",
        authDomain: "your-project.firebaseapp.com",
        projectId: "your-project",
        storageBucket: "your-project.appspot.com",
        messagingSenderId: "1234567890",
        appId: "1:1234567890:web:abcdef……"
      };

  (These values are safe to embed in a web page — that's how Firebase web apps work.)

## 4. Security rules
In **Firestore Database → Rules**, paste the contents of `firestore.rules` (in this
folder) and Publish. See that file for the important access-control choice.

## 5. Send me the config
Paste the `firebaseConfig` object into the chat. I'll bake it into the app,
seed your 96 records into Firestore on first load, and give you the final
deploy-ready file for Firebase Hosting.
