# MimotoFirebaseMailer
A tiny and handy wrapper around the Firebase extension ["Trigger Email from Firestore"](https://extensions.dev/extensions/firebase/firestore-send-email)

```
const firebaseAdmin = require('firebase-admin');

firebaseAdmin.initializeApp({ ... your Firebase config here ... });

const MimotoFirebaseMailer = require('@thesocialcode/mimoto-firebase-toolkit/MimotoFirebaseMailer');
```

```
MimotoFirebaseMailer.sendMail(
    > firebaseAdmin,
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