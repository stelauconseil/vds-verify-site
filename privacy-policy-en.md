---
lang: en
alt_url: /privacy-policy-fr.html
title: "Privacy policy"
description: "VDS Verify privacy policy: seals are verified without being kept on our servers, history is encrypted on your device, no account and no ads."
locale: en_US
---
# VDS Verify Privacy Policy

_Effective date: 2026/12/29_

## 1. Who we are

VDS Verify is an app by Stelau Conseil that reads, decodes and verifies Visible Digital Seals (VDS), including 2D-Doc. Stelau Conseil is the controller for the processing described on this page.

The app needs no account and contains no ads, and we have added no analytics or tracking tools to it.

## 2. Data sent for verification

To verify a seal, the app sends our API:

- **the content of the seal**, which may include personal data written by the document's issuer (name, address, date of birth, portrait, etc.);
- **the app version** and the platform used (iOS or Android);
- **an integrity proof**, described in section 3.

The content of the seal is processed in memory, only to decode it and check its signature. It is not stored on our servers or used for any other purpose. The API is hosted in France by Clever Cloud.

## 3. App integrity proof

To protect our API against abuse, the app attaches proof that it is genuine to its requests. This proof is produced with **App Attest** (Apple) on iOS and **Play Integrity** (Google) on Android. On iOS, a key identifier specific to the installation is registered with our API. It contains neither your name nor the content of the documents you verify.

The content of seals is not sent to Apple or Google for this purpose. On Android, a fingerprint of the request, which does not reveal its content, is sent to Google.

## 4. Data processed on your device

- **Camera, photos and files**: the images and PDFs you scan, import or share to the app are analysed on your device. They are not sent to our servers. If you share a link to a PDF, the app downloads that file from the site concerned.
- **Document text**: the printed text is read on your device to compare it with the seal data. It is neither sent to our servers nor kept. Only the list of fields found or not found is attached to the result.
- **Biometrics**: authentication is handled by your operating system. The app only receives the outcome and has no access to biometric data.

On Android, codes and text are read with ML Kit, a Google library that runs on the device. Google may receive technical data about how it performs, as described in [its documentation](https://developers.google.com/ml-kit/android-data-disclosure).

## 5. History on your device

When history is on, verification results are saved on your device. History is on by default. It is encrypted (AES-256), excluded from system backups and not sent to our servers.

In the settings, you can:

- turn history off, which erases the saved results;
- protect access to it with biometrics;
- choose automatic deletion after 24 hours, 7, 30 or 90 days. Pinned results are kept. Without this setting, results stay on the device until you delete them.

You can also delete a single result or the whole history from the History screen.

## 6. Exports and sharing

PDF and JSON exports contain the data of the result and are not encrypted. They only go to the recipients and apps you choose. The app then deletes its temporary copies, but has no control over the ones you have shared or saved.

## 7. Website

This website uses no tracking cookies. Your choice of light or dark theme is saved in your browser. The site is hosted on GitHub Pages and uses Google Fonts: these providers receive your IP address when you view a page, including from within the app (FAQ, terms of use and privacy policy).

The website and the app contain links to third-party sites, which apply their own privacy policies.

## 8. Your rights

Under the conditions set out in the GDPR, you have rights of access, rectification, erasure, restriction and objection. Write to **privacy at stelau.com** to exercise them. We cannot view, correct or erase the history on your device for you: only you control it.

You can also lodge a complaint with the [CNIL](https://www.cnil.fr/en), the French data protection authority.

## 9. Changes

We may change this policy, in particular when the app evolves. The version in force is published on this page with its effective date.

## 10. Contact

For any question about this policy: **privacy at stelau.com**.
