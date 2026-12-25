# Privacy Policy for Shunipuna Recipe

**Effective Date / Policy Version:** December 24, 2026  
**Publisher:** YgenTech  
**Application:** Shunipuna Recipe (`com.ygentech.recipe.shunipuna.ptymgq`)  
**Contact Email:** shunipuna@ygentech.com  
**Privacy Policy URL:** https://github.com/ygentech/shunipuna/blob/main/privacy_policy.md

YgenTech ("we," "us," or "our") operates the **Shunipuna Recipe** mobile application (the "App"). This Privacy Policy explains what information the App accesses, stores, and shares when you use local features, camera/photo import, the Recipe Assistant, Google Drive Backup, local file export/import, and optional Communities.

By using the App, you acknowledge and agree to this Privacy Policy and the **Data Backup & App Update Disclaimer** below.

---

## 1. Eligibility (Minimum Age)

Shunipuna Recipe is intended for users aged **16 and older**. We do not knowingly collect personal information from anyone under 16 years of age. If you believe someone under 16 has provided personal information through the optional Communities feature, please contact us at **shunipuna@ygentech.com** so we can delete it.

---

## 2. Permissions & Device Access

Shunipuna Recipe requests only the **`INTERNET`** permission in its Android manifest. It does **not** request broad storage, camera, microphone, contacts, or location permissions.

- **Photo Selection:** Uses the zero-permission Android Photo Picker (`PickVisualMedia`). The App can only access the specific photo you select.
- **Taking a Photo:** Uses the system camera intent (`TakePicture`) to capture a photo of a handwritten recipe and saves it temporarily inside the App's private cache directory via `FileProvider`.
- **Export & Import Files:** Uses the Android Storage Access Framework (`CreateDocument` / `OpenDocument`). The App can only read or write the specific backup file you choose.

---

## 3. Information Stored Locally on Your Device

By default, your personal data stays on your device:

- **App Database (Room):** Recipes, meal plans, event plans, and event plan items.
- **App Preferences (`SharedPreferences`):** Selected theme, font preferences, your accepted disclaimer version, and a boolean flag indicating whether Google Drive Backup is connected.
- **No Persisted Google Drive Tokens:** Google Drive OAuth access tokens are **never** saved to disk.
- **Android Auto Backup:** The App has Android Auto Backup enabled (`allowBackup="true"`). Depending on your device settings, Android may back up local app data to your personal Google account.

---

## 4. Google Drive Backup (Optional)

If you choose to enable **Google Drive Backup** (one-tap sign-in):

- **Minimal Scope (`drive.file`):** The App uses Google Play Services `AuthorizationClient` with the `https://www.googleapis.com/auth/drive.file` scope. This allows the App to create, read, and update **only** the backup file it creates (`recipes_backup.json`). It cannot access any other files in your Google Drive.
- **Backup Contents:** Your `recipes_backup.json` file contains your recipes, meal plans, event plans, event plan items, a backup timestamp, and a generic device label (`"Android Device"`).
- **Token Handling & Disconnect:** OAuth access tokens are held strictly **in memory** during your active session and are never transmitted to YgenTech servers. Tapping **Disconnect** clears the in-memory token, resets your local connected flag, and sends a revocation request to Google (`https://oauth2.googleapis.com/revoke`).
- **Restore Safety:** When restoring from Google Drive, the App validates the backup JSON before replacing local database records.

---

## 5. Export & Import Backup Files (Optional)

You can export your data to a JSON backup file or import a previously exported file using Android's system file picker:

- Exported files contain the same payload as Google Drive backups (recipes, meal plans, event plans, event plan items, timestamp, and device label).
- You control where the file is saved (local storage, SD card, or a cloud provider of your choice). YgenTech does not receive a copy of exported or imported files.
- Imported backup files are validated before overwriting local data.

---

## 6. Communities & Cloud Sharing (Optional)

Using **Communities** is optional and requires signing in with Google (via Android Credential Manager and Firebase Authentication). Private recipes remain local unless you explicitly choose to share them to a community.

When you sign in and create or join a community:

- **Firebase Authentication Account:** Stores your unique user ID, Google email address, display name, profile photo URL (if provided by Google), and sign-in timestamps.
- **Firestore User Profile (`users/{userId}`):** Stores your unique user ID, display name, accepted Terms version, acceptance timestamp, and account timestamps. **Your email address is not stored in Firestore.**
- **Creating a Community:** You become the community owner. Communities are private, member-only spaces (up to 100 members). An invite code is generated so others can join only with the exact code (invite codes cannot be publicly listed or browsed).
- **Joining a Community:** Requires entering an exact invite code. Once joined, you can view recipes shared by members of that community and save ("fork") copies into your local collection.
- **Shared Community Recipes:** Readable only by members of that community. Recipe authors and the community owner can delete shared recipes. When a member forks a shared recipe, the recipe's fork counter is incremented.

---

## 7. Recipe Assistant (AI) & Web Recipe Import

- **Recipe Assistant:** Powered by Firebase AI Logic (Google Gemini models) and protected by Firebase App Check (reCAPTCHA Enterprise in release builds) to prevent abuse. When you chat with the assistant or attach a photo of a handwritten recipe, your message and/or image are transmitted securely over HTTPS to Google's AI services to parse, organize, or generate recipe content.
- **Session Handling:** Recipe Assistant chat history and attached images are kept in app memory during your session and are not saved to YgenTech databases.
- **Importing from Web URLs:** When you paste a recipe URL, the App fetches the public webpage directly from your device (with size limits and safeguards blocking private/local network addresses) and sends the extracted recipe text to the Recipe Assistant to structure it.
- **External Links:** Links to third-party sites (such as recipe sources, YouTube videos, or this Privacy Policy) open outside the App and are governed by those websites' own privacy policies.

---

## 8. Analytics, Advertising & Data Sharing

- Shunipuna Recipe contains **no third-party advertising SDKs** and **no third-party analytics or tracking SDKs**.
- We do **not** sell, rent, or trade your personal information.
- Data is processed only by the core infrastructure providers needed for features you choose to use: **Google / Firebase** (Authentication, Cloud Firestore, Firebase AI Logic, App Check) and **Google Drive** (only if you enable Drive Backup).

---

## 9. Data Backup & App Update Disclaimer

**Important — Please Back Up Before Updating:**

You are solely responsible for backing up all of your recipes, meal plans, and event plans (using **Google Drive Backup** or **Export File** under **Preferences → Backup & Sync**) **before updating, reinstalling, or clearing data for the App, or changing devices**.

To the maximum extent permitted by applicable law, **YgenTech is not liable for any data loss, corruption, deletion, or missing recipes, meal plans, or event plans** that may occur during or as a result of app updates, operating system updates, reinstallations, device changes, or restore/import operations.

---

## 10. Data Retention, Security & Deletion

- **Security:** All network communication with Google and Firebase services uses encrypted HTTPS/TLS connections. Firestore security rules enforce strict owner-only and member-only access controls with default-deny protections.
- **Deleting Local Data:** You can delete individual recipes/plans inside the App, clear app storage, or uninstall the App.
- **Deleting Google Drive Backups:** You can disconnect Google Drive inside the App and delete `recipes_backup.json` from your Google Drive at any time. You can also revoke App access in your Google Account security settings.
- **Deleting Community Data & Accounts:** You can delete recipes you shared inside a community, leave a community, or (if you are the owner) delete a community directly in the App. To request deletion of your Firebase Authentication account, Firestore profile, and any remaining community records you own or authored, email **shunipuna@ygentech.com**. We aim to complete verified deletion requests within **60 days**. Note that copies of shared recipes already forked by other members remain in those members' local collections.

---

## 11. Governing Law

This Privacy Policy is governed by and construed in accordance with the laws of the **Province of Ontario** and the federal laws of **Canada** applicable therein, without regard to conflict-of-law principles.

---

## 12. Changes to This Privacy Policy

We may update this Privacy Policy and the in-app disclaimer from time to time. When we do, we will update the Effective Date / Policy Version at the top of this page and, for material changes, prompt you to review and accept the updated version inside the App.

---

## 13. Contact Us

If you have questions, requests, or concerns about this Privacy Policy or your data, please contact:

**YgenTech**  
Email: shunipuna@ygentech.com  
Privacy Policy: https://github.com/ygentech/shunipuna/blob/main/privacy_policy.md
