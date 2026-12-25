# Cash Book (Android)

Cash Book is an offline lending tracker for a family. Each family member is a lender with their own profile. You record who borrowed whose money, at what monthly interest rate, and every payment. The app shows what is outstanding, how much interest has been earned, and what is due or overdue.

It only keeps records. It never moves money, has no account or login, and does not send your data anywhere. Everything stays on the phone (back up from Settings).

- Interest in % per month (simple, compound, flat or none), interest-first auto split of payments
- Family member profiles, borrower profiles with call / WhatsApp and a shareable statement
- Due reminders: 2 days before and on the due date (9:00 AM)
- Reports: lent vs recovered, by member, by borrower; CSV export; JSON backup and restore; optional app lock

This repository holds only the downloadable app. The source code is private.

## Install (sideload the APK)

1. On your Android phone, open the [latest release](https://github.com/sricharanvuppu/cash-book-releases/releases/latest) and download the `CashBook-v…apk` file.
2. Open the downloaded file. If Android asks, allow your browser or file manager to **Install unknown apps** (Settings → Apps → Special app access → Install unknown apps).
3. Tap **Install**, then **Open**. Allow notifications so due reminders can arrive.
4. To try it with demo data: tap your avatar on Home → Settings → **Load sample data**.

Requirements: Android 7.0 or newer on a 64-bit (arm64) phone. Play Protect may warn because the app is not from the Play Store; choose **Install anyway**.

To update later, install the newer APK over the old one; your data is kept. It is signed with the same key every time.

## Screenshots

| Home | Family member | Loan |
| --- | --- | --- |
| ![Home](screenshots/01-home.png) | ![Member](screenshots/02-member-father.png) | ![Loan](screenshots/04-loan-detail.png) |
| **Record payment** | **Borrower** | **Loans** |
| ![Payment](screenshots/05-record-payment.png) | ![Borrower](screenshots/07-party.png) | ![Loans](screenshots/08-loans.png) |
| **Reports** | **New loan** | **Fully repaid** |
| ![Reports](screenshots/09-reports.png) | ![New loan](screenshots/10-new-loan.png) | ![Repaid](screenshots/11-fully-repaid.png) |
