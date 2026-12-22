# MediBook HTML-matched Android integration

The Android launcher now displays the complete supplied MediBook HTML experience in a full-screen WebView. The original HTML's Inter typography, SVG MediBook logo, exact SVG menu icons, soft-blue styling, doctor illustrations, and screen markup are bundled in `app/src/main/assets/medibook.html`.

The app keeps the existing Firebase project and adds Firebase Storage support for profile images and chat attachments. Email/password Authentication, profile documents, appointment records/status updates, patient chat storage, and booking notifications are connected to Firebase.

See `README.md` for setup steps, Firebase rules, and features that remain demo-only because the supplied HTML does not include a real payment processor, video/voice-call service, social OAuth configuration, doctor-side inbox, or medical-record backend.


## Patient profile and doctor images update

- Removed the patient-facing **Manage Doctor Photos** entry and its upload/drawer screen.
- Bundled the seven supplied `.jpeg` portraits under `app/src/main/assets/doctorprofile/`, mapping each image filename to the corresponding doctor record by name. The common avatar renderer displays each portrait across all screens.
- Voice/video call entry now requires an active appointment for the selected doctor in the signed-in patient's Firestore records. The Android Firebase bridge verifies ownership, doctor identity, appointment ID, and active status before showing the call simulation.
- The call UI remains a prototype simulation; this update enforces access but does not add live audio/video transport.
