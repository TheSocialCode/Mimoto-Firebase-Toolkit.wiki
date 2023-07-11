The Mimoto Firebase Toolkit offers a set of ready to use modules your can add to your [Firebase Cloud Functions](https://firebase.google.com/docs/functions), a serverless framework that lets you automatically run backend code in response to events triggered by Firebase features and HTTPS requests. 

The modules in this toolkit offer frequently needed functionality thats help you rapidly create projects with the [Mimoto](https://thesocialcode.com/mimoto) and [Firebase](https://firebase.google.com) combination.

## Getting started
To start using one or more modules from the Mimoto Firebase Toolkit you need to setup a couple of line of code to the index.js in your Firebase 'functions' folder.

**Import Firebase classes**
```
const firebaseAdmin = require('firebase-admin');
```

**Config Firebase**
```
firebaseAdmin.initializeApp({ ... your Firebase config here ... });
```

That's it! You're all good to start using the Mimoto Firebase Toolkit.

## In this package

- [MimotoFirebaseMailer](https://github.com/TheSocialCode/Mimoto-Firebase-Toolkit/wiki/MimotoFirebaseMailer) - A tiny and handy wrapper around the Firebase extension [Trigger Email from Firestore](https://extensions.dev/extensions/firebase/firestore-send-email).
- [MimotoFirebaseGPT](https://github.com/TheSocialCode/Mimoto-Firebase-Toolkit/wiki/MimotoFirebaseGPT) - A tiny communication focused layer on top of OpenAI's [GPT](https://platform.openai.com/docs/guides/gpt).

