A tiny and handy wrapper around the Firebase extension [Trigger Email from Firestore](https://extensions.dev/extensions/firebase/firestore-send-email).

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

            // pass absolute paths to templates
            text: { src: __dirname + '/path/to/your/template.txt' },
	    html: { src: __dirname + '/path/to/your/template.html' }
        }
    },
    { ... your data ... }
);
```

**Example template**
```
Hi {{ recipient.name }},

We'd love you to join our team:
{{ link }}

Best wishes,

{{ sender.name }} ✨ {{ sender.pronouns}}
```

**Example data**
```
{
    "recipient": {
        "name": "Margaret"
    },
    "recipient": {
        "name": "Ada",
        "pronouns": "(she/her)",
    },
    "link": "https://ogcoders.com/join"
}
```