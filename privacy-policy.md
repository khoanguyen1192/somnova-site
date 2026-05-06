# Privacy Policy

**Last updated: May 6, 2026**

Somnova ("we", "our", or "us") is committed to protecting your privacy. This policy explains what data we collect, how we use it, and your rights.

---

## 1. Data We Collect

**By default, Somnova collects no personal data.** The app is local-first — your dreams, transcripts, and interpretations are stored on your device using SwiftData and never leave it unless you explicitly enable iCloud sync.

- **Dream entries & transcripts:** Stored locally on your device. Never transmitted to our servers.
- **Voice recordings:** Transcribed on-device using Apple's Speech framework. Audio is not stored or sent anywhere.
- **Apple ID (optional):** Only if you choose Sign in with Apple to enable iCloud sync. We receive only an anonymised user identifier from Apple.
- **Crash diagnostics:** Anonymous crash reports to help us fix bugs. No personal data is included.

---

## 2. Dream Interpretation

When you request an AI interpretation, your dream transcript is sent to our secure Cloud Function (hosted on Firebase) which calls OpenAI's API. The transcript is used solely to generate the interpretation and is not stored on our servers or used to train AI models. We process this data under a data processing agreement with OpenAI.

---

## 3. iCloud Sync (Optional)

If you sign in with Apple, your dream data is synced via your personal iCloud account using Firebase. This data is encrypted in transit and at rest. Only you can access it — we cannot read your synced data.

---

## 4. Subscriptions

In-app purchases are processed by Apple. We use RevenueCat to manage subscription state. RevenueCat receives an anonymised App Store receipt — no payment card or billing details are shared with us. See [RevenueCat's Privacy Policy](https://www.revenuecat.com/privacy) for details.

---

## 5. Third-Party Services

- **Firebase (Google):** Cloud Functions for AI proxy, optional Firestore sync. [Firebase Privacy](https://firebase.google.com/support/privacy)
- **OpenAI:** Dream interpretation. Transcripts sent per-request, not stored. [OpenAI Privacy](https://openai.com/policies/privacy-policy)
- **RevenueCat:** Subscription management. [RevenueCat Privacy](https://www.revenuecat.com/privacy)

---

## 6. Data Retention

Local data is retained until you delete the app or individual entries. If iCloud sync is enabled, data is retained until you delete your account or remove it from iCloud. We retain no personal data on our own servers.

---

## 7. Your Rights

- **Access & export:** All your data is on your device and accessible at any time.
- **Deletion:** Delete individual dreams in-app, or delete the app to remove all local data. To remove iCloud data, delete via your iCloud settings.
- **GDPR / CCPA:** If you are in the EU or California and have additional requests, contact us at the address below.

---

## 8. Children's Privacy

Somnova is not directed at children under 13. We do not knowingly collect data from children under 13. If you believe a child has provided us with personal information, please contact us and we will delete it.

---

## 9. Changes to This Policy

We may update this policy from time to time. We will notify you of significant changes through an in-app notice. Continued use of the app after changes constitutes acceptance of the updated policy.

---

## 10. Contact

Questions about this policy? Email us at [support@somnova.app](mailto:support@somnova.app)
