# SR Cash Book (Android)

SR Cash Book is an offline tracker for money your family lends, borrows and puts into chit funds. The Family tab lists only your family members; each one can lend out money, borrow money and hold chits. Outside borrowers and lenders are kept with their loans: the Loans list shows who took or gave each loan, and tapping a name opens their statement. You record whose money was lent to whom, at what monthly interest rate, and every payment. The app shows what is outstanding, how much interest has been earned, and what is due or overdue.

It only keeps records. It never moves money, has no account or login, and does not send your data anywhere. Everything stays on the phone. You can back it up from Settings, or to your own Google Drive.

- Interest in % per month (simple, compound, flat or none), interest-first auto split of payments
- Family: each family member's book (lent out by borrower, borrowed by lender, their chits, history); loans between family members
- Contacts: everyone outside the family in one list (Loans → Contacts), with search by name or phone and what each owes; statement page with call / WhatsApp, a shareable statement and a history of closed loans
- Extend, lend more, change rate or close a loan; yearly compounding of unpaid interest; promissory note photos
- Chits: each family member in their own colour; auction or fixed, monthly payments, taking the pot with commission, and a closing summary
- Archive of completed loans and chits; light and dark themes
- Due reminders: 2 days before and on the due date (9:00 AM)
- Reports: lent vs recovered, by family member, by borrower; CSV export; JSON backup and restore; optional app lock

This repository holds only the downloadable app. The source code is private.

## Install (sideload the APK)

1. On your Android phone, open the [latest release](https://github.com/sricharanvuppu/cash-book-releases/releases/latest) and download the `SR-Cash-Book-v…apk` file.
2. Open the downloaded file. If Android asks, allow your browser or file manager to **Install unknown apps** (Settings → Apps → Special app access → Install unknown apps).
3. Tap **Install**, then **Open**. Allow notifications so due reminders can arrive.
4. To try it with demo data: tap your avatar on Home → Settings → **Load sample data**.

Requirements: Android 7.0 or newer on a 64-bit (arm64) phone. Play Protect may warn because the app is not from the Play Store; choose **Install anyway**.

To update later, install the newer APK over the old one; your data is kept. It is signed with the same key every time. The latest version is 1.1.3 (small-screen and keyboard fixes for Contacts and Chits).

## Screenshots

| Home | Family member | Loan |
| --- | --- | --- |
| ![Home](screenshots/01-home.png) | ![Member](screenshots/02-member-father.png) | ![Loan](screenshots/04-loan-detail.png) |
| **Record payment** | **Borrower** | **Loans** |
| ![Payment](screenshots/05-record-payment.png) | ![Borrower](screenshots/07-party.png) | ![Loans](screenshots/08-loans.png) |
| **Reports** | **New loan** | **Fully repaid** |
| ![Reports](screenshots/09-reports.png) | ![New loan](screenshots/10-new-loan.png) | ![Repaid](screenshots/11-fully-repaid.png) |
