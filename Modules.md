# Introduction
The Mimoto Firebase Toolkit offers a set of ready to use modules your can add to your [Firebase Cloud Functions](https://firebase.google.com/docs/functions), a serverless framework that lets you automatically run backend code in response to events triggered by Firebase features and HTTPS requests.

# Getting started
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

# MimotoFirebaseMailer
A tiny and handy wrapper around the Firebase extension ["Trigger Email from Firestore"](https://extensions.dev/extensions/firebase/firestore-send-email).

**Import Mimoto classes**
```
const MimotoFirebaseMailer = require('@thesocialcode/mimoto-firebase-toolkit/MimotoFirebaseMailer');
```

**Usage**
```
MimotoFirebaseMailer.sendMail(
    firebaseAdmin,
    {
        to: "The recipient's email",
        from: "The sender's email",
        subject: "The mail's subject",
        templates: {

            // pass templates as strings
            text: "Your text template"
            html: "Your html template"

            or

            // pass paths to templates
            text: { src: __dirname + '/path/to/your/template.txt' },
	    html: { src: __dirname + '/path/to/your/template.html' }
        }
    },
    { ... your data ...}
);
```

**Example template**
```
Hi {{ recipient.name }},

You are invited to join the team:
{{ link }}

Best wishes,

{{ sender.name }} ✨ {{ sender.pronouns}}
```

**Example data**
```
{
    "recipient": {
        "name": "The recipient's name"
    },
    "recipient": {
        "name": "The senders's name",
        "pronouns": "The senders's pronouns",
    },
    "link": "This project's link to add to the email"
}
```

# MimotoFirebaseGPT
A tiny conversational layer on top of ["OpenAI's GPT"](https://platform.openai.com/docs/guides/gpt) API.

**Import Mimoto classes**
```
const MimotoFirebaseMailer = require('@thesocialcode/mimoto-firebase-toolkit/MimotoFirebaseGPT');
```

**Usage**
```
MimotoFirebaseMailer.sendMail(
    firebaseAdmin,
    {
        to: "The recipient's email",
        from: "The sender's email",
        subject: "The mail's subject",
        templates: {

            // pass templates as strings
            text: "Your text template"
            html: "Your html template"

            or

            // pass paths to templates
            text: { src: __dirname + '/path/to/your/template.txt' },
	    html: { src: __dirname + '/path/to/your/template.html' }
        }
    },
    { ... your data ...}
);
```