# Introduction
The Mimoto Firebase Toolkit offers a set of ready to use modules your can add to your [Firebase Cloud Functions](https://firebase.google.com/docs/functions), a serverless framework that lets you automatically run backend code in response to events triggered by Firebase features and HTTPS requests.

# Getting started
To start using one or more modules from the Mimoto Firebase Toolkit you need to setup a couple of line of code to the index.js in your Firebase 'functions' folder.

**// import Mimoto classes**
```
const MimotoFirebaseMailer = require('@thesocialcode/mimoto-firebase-toolkit/MimotoFirebaseMailer');
```

**// import Firebase classes**
```
const firebaseAdmin = require('firebase-admin');
```

**// import NodeJS classes**
const path = require('path');

**// config Firebase**
firebaseAdmin.initializeApp({ ... your Firebase config here ... });
```

That's it! You're all good to start using the Mimoto Firebase Toolkit.

# MimotoFirebaseMailer
A tiny and handy wrapper around the Firebase extension ["Trigger Email from Firestore"](https://extensions.dev/extensions/firebase/firestore-send-email)

```
MimotoFirebaseMailer.sendMail(
    firebaseAdmin,
    {
        to: 'email of the recipient',
        from: 'email of the sender',
        subject: 'your subject',
        templates: {
            text:
            html:
        }
    },
    { ... your data ...}
);
```