# MimotoFirebaseMailer
A tiny and handy wrapper around the Firebase extension ["Trigger Email from Firestore"](https://extensions.dev/extensions/firebase/firestore-send-email)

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