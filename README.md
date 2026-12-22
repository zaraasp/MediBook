# MediBook – HTML-matched Android app

This Android Studio project uses the supplied `medibook_interactive_preview.html` as the actual in-app UI. The HTML is bundled at `app/src/main/assets/medibook.html` and displayed edge-to-edge in a WebView, so the typography, MediBook SVG logo, doctor artwork, rounded cards, colors, bottom-navigation icons, booking flow, chat screens, and other prototype layouts come from the same source instead of being redrawn as approximate Android XML screens.

## Open and run

1. Extract the project ZIP.
2. Open the `MediBook` folder in Android Studio.
3. Allow Gradle Sync to complete (internet is required the first time if Gradle 9.6.0 is not cached).
4. In Firebase Console, make sure the Android app is registered with package name `com.example.medibook` and that the existing `app/google-services.json` belongs to that app.
5. Enable **Authentication → Email/Password**.
6. Create/enable Cloud Firestore and Firebase Storage.
7. Publish the rules in `firestore.rules` and `storage.rules` to the same Firebase project (Firebase Console → Rules).
8. Run the `app` configuration on a device or emulator with internet access.

The reference HTML loads Tailwind CSS and the Inter font from their CDN URLs, just as the supplied preview does. Keep internet access enabled for the exact reference styling to load. The app keeps the preview's `9:41` status strip as part of the original design and removes only the surrounding desktop preview controls and simulated phone bezel.

## Authentication choice

This Android app intentionally uses email/password authentication only. Google, Facebook, and Apple sign-in buttons and provider flows are not included. The Google Services Gradle plugin and `google-services.json` remain because Firebase uses them to initialize the existing Firebase project; they do not add Google account sign-in to the app.

## Firebase-connected features

- Email/password registration and login through Firebase Authentication.
- Password-reset email through Firebase Authentication.
- User profile data stored in `users/{uid}` in Cloud Firestore.
- Profile photo uploads to Firebase Storage; the resulting download URL is stored in the user's Firestore profile.
- Appointment creation, loading, cancellation, and completion in the existing `appointments` collection. Appointment documents retain the original fields (`userId`, `patientName`, `doctorName`, `doctorSpeciality`, `speciality`, `symptoms`, `consultationType`, `painLevel`, `appointmentDate`, `appointmentTime`, `status`, `createdAt`) and add the selected appointment/payment metadata from the HTML form.
- Patient chat text messages and image/video attachments saved in the signed-in user's `users/{uid}.chats` map. Attachments are uploaded to Firebase Storage.
- Booking notifications saved in the signed-in user's `users/{uid}.notifications` array; opening the notification screen marks them read.
- Patient-owned medical records stored in `users/{uid}/medicalRecords/{recordId}`, with private optional attachments in Firebase Storage.

The native Firebase bridge checks that an appointment belongs to the signed-in user before changing its status. Chat writes use a Firestore transaction so a message to one doctor does not overwrite conversations with other doctors.

## Prototype-only / configuration-dependent features

The supplied HTML is an interactive preview, not a complete telehealth/payment backend. These items remain faithful to its prototype behavior and must not be mistaken for production integrations:

- **Voice/video calls:** the original HTML contains a simulated call screen and timer, not a real media call. The call screen is now locked unless the signed-in patient has a still-upcoming Firestore appointment with that doctor. Each attempt re-checks appointment ownership and status in Firestore; completed, cancelled, missing, or another patient's appointments do not unlock it. A real call still needs a doctor-side app plus WebRTC or a calling provider and signaling infrastructure.
- **Payments:** payment-method selection and confirmation are demo UI only. No payment gateway, merchant account, or payment verification endpoint is configured; saving a booking does not charge a card or transfer money.
- **Medical records:** the old static sample cards have been replaced by patient-owned records in `users/{uid}/medicalRecords/{recordId}`. Patients can add, list, open, and delete their own records. Optional PDF/JPG/PNG attachments are stored privately in Firebase Storage at `medical_records/{uid}/...`; each record is labeled patient-provided, not doctor-verified.
- **Doctor replies:** chat messages are persisted under the patient's Firebase profile. This project does not include a clinician account/dashboard or automated doctor-response service, so messages are not delivered to or answered by a real doctor yet.
- **Doctor directory and doctor details:** the seven doctor profiles remain the static sample data from the HTML. The seven portraits supplied separately are bundled in `app/src/main/assets/doctorprofile/` and mapped by each doctor's name and matching image filename, so the same portrait is reused throughout doctor cards, profile pages, appointments, chat, and the call screen. The patient-facing photo-management controls have been removed.

## Firebase Rules

The project includes suggested owner-scoped rules in `firestore.rules` and `storage.rules`. Publish them in the Firebase Console before testing the corresponding Firebase features. Review them against any existing production rules first; publishing new rules replaces the rules currently in the console.

## Build verification

The source project was checked for XML parsing errors, JavaScript syntax errors, Android view/resource references, and consistency between the HTML bridge methods and Java bridge methods. An APK build could not be completed in this environment because the Gradle wrapper needs Gradle 9.6.0 from `services.gradle.org`, and that host was unreachable. Open the project in Android Studio with Gradle download access to complete the build and run device testing.

For Firebase CLI users, the included `.firebaserc` selects project `medibook-54919`; after installing/logging in to the Firebase CLI, you can publish the included rules with `firebase deploy --only firestore:rules,storage`. In-app notifications are stored in Firestore; Firebase Cloud Messaging push notifications are not configured in this project.

## Validation and scheduling updates
- Appointment dates are filtered against the current date in Asia/Jakarta, and the selected date/time is checked again before booking.
- The Android Firebase bridge independently rejects appointment timestamps that are not in the future.
- Notification badge visibility is based on unread Firestore notification entries; opening Notifications marks entries as read and persists that state.
- Profile email format and phone format are validated. Firebase Authentication enforces email uniqueness; Firestore checks phone-number uniqueness across user profiles.
- New passwords must be at least 10 characters and contain uppercase, lowercase, a number, and a symbol. Passwords are not globally unique identifiers; Firebase Authentication stores password credentials securely and does not expose a way to check whether another user has chosen the same password.
- Existing appointment records owned by the signed-in user whose doctor is Adrian Wijaya (or doctorId `adrian`) are removed when appointments are next loaded. No other user's records are touched.

## Android project requirement checklist

The project includes the following Android implementation points (the native screens are retained alongside the bundled WebView interface):

1. **Intent and Activity** — activities are declared in `app/src/main/AndroidManifest.xml`. Navigation uses explicit Android `Intent`s in `AppNavigation.java`, `DoctorDetailsActivity.java`, `BookingActivity.java`, `BookingConfirmationActivity.java`, and other activity classes. The launcher screen is `MediBookWebActivity`.
2. **Form components** — `app/src/main/res/layout/activity_register.xml` contains text inputs (`etFullName`, `etEmail`), password inputs (`etPassword`, `etConfirmPassword`), a terms `CheckBox`, and the `Create Account` button. `app/src/main/res/layout/activity_booking.xml` contains patient text inputs, a `Spinner` (`spinnerSpeciality`), consultation `RadioButton`s (`rbOnline`, `rbOffline`), a `SeekBar` (`seekPainLevel`), and booking action buttons. These controls are wired in `RegisterActivity.java` and `BookingActivity.java`.
3. **Database** — Firebase Authentication handles account sign-in/registration; Cloud Firestore stores profile, appointment, and app records; Firebase Storage stores attachments. The native integration is in `MediBookWebActivity.java` and the related activity classes.
4. **Workflow and design** — the app provides registration/login, doctor discovery, doctor details, booking, booking confirmation, appointment management, profile, and chat flows. The bundled interface is `app/src/main/assets/medibook.html`; Android hosts it in `MediBookWebActivity`.

**Appointment action label update:** the appointment action is now labelled **Complete** in English and **Selesaikan** in Indonesian (instead of “Mark Completed” / “Tandai Selesai”).
