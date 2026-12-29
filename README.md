# Klinik Dr. Prevents — Overdue STD Lab Report

A real-time web-based **Night Shift 24-Hour Overdue STD Lab Report** tool for CCR staff, built with HTML, Tailwind CSS, and **Firebase Cloud Firestore** for instant multi-device synchronization.

## Key Features
- **Real-Time Firebase Sync:** All active rows, branches, test codes, report date/time, and history snapshots sync live across PCs and mobile devices via Cloud Firestore (`std_lab_reports`, `std_lab_settings`, `std_lab_history`).
- **Dynamic Branch & Test Management:** Easily add or remove branches and test codes directly from the portal.
- **Custom Zero-Grey UI:** Black & Gold outer shell with a clean Navy & Steel Blue office table and custom dropdown pickers for mobile and desktop.
- **Automatic Vertical Merging:** Matching Branch, Patient Name, and ID Number entries merge automatically for cleaner reporting.
- **Mandatory Date & Time Validation:** Prompts staff to set the report date and shift time before exporting.
- **Auto-Archived History & Exports:** Automatically saves a snapshot to Firebase History on every export:
  - Copy WhatsApp Report
  - Export CSV
  - Download PNG
  - Print / PDF
