---
layout: faq
lang: en
locale: en_US
alt_url: /faq-fr.html
title: Frequently asked questions
description: "VDS Verify FAQ: what a Visible Digital Seal (VDS) or 2D-Doc is, supported documents, how signature verification works, data privacy."
faq:
  - q: What is a Visible Digital Seal (VDS)?
    a: |
      A Visible Digital Seal (VDS, in French *Cachet Électronique Visible* or CEV) is a 2D code (Datamatrix or QR Code) printed on a document. It contains the document's key data and an electronic signature. Scanning it proves that the document was issued by the stated authority and that its data has not been tampered with.

      The main formats are the French **2D-Doc** from [ANTS](https://ants.gouv.fr/nos-missions/les-solutions-numeriques/2d-doc), the French **AFNOR XP Z42-101 to XP Z42-105** standards, the international **ISO 22376:2023** standard and the ICAO **VDS** (Doc 9303 Part 13) and **VDS-NC**.
  - q: What types of VDS are supported?
    a: |
      VDS Verify decodes and verifies:

      - **Every 2D-Doc (AFNOR XP Z42-101 to XP Z42-104)**, including those printed on:
        - French national identity card
        - Restricted information statement (RIR)
        - Secure driving entitlement certificate (ADCS)
        - Crit'Air sticker
        - Energy bills (EDF for example)
        - Phone bills (Free for example)
        - … and any other document compliant with the [2D-Doc](https://ants.gouv.fr/nos-missions/les-solutions-numeriques/2d-doc) standard
      - **Every VDS compliant with AFNOR XP Z42-105**, including those printed on:
        - The single-use identity proof of [France Identité](https://france-identite.gouv.fr/justificatif/)
        - The certified digital identity request of [France Identité](https://france-identite.gouv.fr/identite-numerique-certifiee/)
      - **Every VDS compliant with ISO 22376:2023**, including those printed on:
        - [French recreational motor boat licence](https://www.mer.gouv.fr/le-permis-plaisance-permis-de-conduire-les-bateaux-de-plaisance-moteur#summary-target-0)
      - **ICAO VDS according to Doc 9303 Part 13**, Datamatrix seals defined by the International Civil Aviation Organization for travel documents, including German seals compliant with **BSI TR-03137**
      - **ICAO VDS-NC**, QR Code seals defined by the International Civil Aviation Organization for travel and health documents
  - q: How do I verify a France Identité identity proof?
    a: |
      Open VDS Verify and scan the 2D code printed on the identity proof. The app verifies the seal's electronic signature and displays the proof's data (names, date of birth, validity period, recipient). If the displayed data matches the document and the status is "Valid VDS", the proof is authentic.
  - q: How do I scan a paper document?
    a: |
      Tap the **Document** tab, then **Scan a document**: your phone's document scanner opens. Snap the whole page, no need to aim at the code: VDS Verify finds the 2D-Doc (Datamatrix or QR Code) on the page and verifies it. Handy for an A4 document or a code too small to aim at up close.

      Is the document already a photo or a file (a PDF received by email, a screenshot)? Tap **Document**, then **Import from the photo library** or **Import from files**: VDS Verify looks for the 2D-Doc in the image or in the pages of the PDF.
  - q: Can I verify a document received in another app?
    a: |
      Yes. In your email app, Photos, Files or Safari, open the **Share** menu and choose **VDS Verify**: the check starts on the image or PDF, one file at a time. If a PDF requires signing in within Safari, save it to Files first, then import it.
  - q: Are expired documents flagged?
    a: |
      Yes, when the seal holds an expiry date, or a validity period and a start date. In the second case, the app says the expiry date is estimated. The document's validity is separate from the validity of its signature.
  - q: What does the match with the 2D-Doc mean?
    a: |
      A genuine 2D-Doc can be copied onto a forged document: its signature stays valid, but the printed information is no longer its own. When you scan or import a whole document, VDS Verify reads the text printed on the page and looks for each 2D-Doc field in it (name, address, amounts, reference tax income…), allowing for formatting differences (dates, spaces in amounts, decimals).

      Next to the 2D-Doc status, the result shows a confidence index:

      - **Document intact**: every key field is printed on the page;
      - **Partial match**: one key field was not found, often a reading error: check it by eye;
      - **Document does not match**: the holder's name or several key fields are missing from the page;
      - **Not verifiable**: too few fields to compare.

      The field-by-field detail is in the Details tab and in the PDF and JSON exports. This index is an aid: only the signature proves the 2D-Doc is authentic.
  - q: How does VDS verification work?
    a: |
      To decode and verify a VDS, VDS Verify:

      1. Scans and decodes the Datamatrix or QR Code;
      2. Retrieves electronic signature certificates from a Trusted List issued by [ANTS](https://ants.gouv.fr/);
      3. Checks the validity of the signing certificate (validity dates and revocation);
      4. Verifies the VDS electronic signature;
      5. Displays the decoded data and electronic signature information.
  - q: Is VDS Verify free?
    a: |
      Yes. VDS Verify is free, with no account and no ads, on [iPhone](https://apps.apple.com/app/vds-verify/id6463440128) and [Android](https://play.google.com/store/apps/details?id=com.stelau.vdsverify).
  - q: Is personal data stored?
    a: |
      The VDS to decode is sent to our decoding API, which performs the operations above and returns the result and decoded data. The API processes this data in memory: nothing is stored in any form and the API generates no logs.

      The text printed on a scanned or imported document is read on your phone, for the match with the 2D-Doc: it is never sent or kept.

      The VDS Verify mobile app can keep a local history, on your phone only, containing the decoding results. This history is encrypted (AES-256) and excluded from system backups. You can turn it off, erase it, lock it with biometrics or auto-delete it after 24 hours, 7, 30 or 90 days (pinned results are kept).
  - q: Who can issue VDS?
    a: |
      VDS Verify is built on Stelau's VDS creation, encoding and signing API, used in production by the French Ministry of the Interior for [France Identité](https://france-identite.gouv.fr/justificatif/). To add VDS to your own documents, [contact us](mailto:contact@stelau.com).
---
