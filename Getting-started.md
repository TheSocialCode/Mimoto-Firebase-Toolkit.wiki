# Introduction
The Mimoto Firebase Toolkit offers a set of ready to use modules your can add to your [Firebase Cloud Functions](https://firebase.google.com/docs/functions), a serverless framework that lets you automatically run backend code in response to events triggered by Firebase features and HTTPS requests.

# Configure Firebase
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