# SteelCraft — Metal Fabrication GST Billing & Business Suite (`v1.0.18`)

Commercial offline-first Windows desktop ERP built for Indian metal, structural steel, rolling shutter, grill, and shed fabrication workshops (`Windows 7, 8.1, 10 & 11`).

> **Commercial Licensed Desktop Software — Proprietary & Paid Product**  
> **Interactive Portfolio Demo (Sample Data Only — No Download Required):** **[Launch Locked Portfolio Preview](https://molt5678-create.github.io/fabrication-billing-updates/demo/)**  
> Product Overview: **[https://molt5678-create.github.io/fabrication-billing-updates/](https://molt5678-create.github.io/fabrication-billing-updates/)**

---

## Key Features (`v1.0.18`)

- **Per-User Isolated Local SQLite:** Every account's invoices, estimates, delivery challans, client contacts, Khata ledgers, material rates, purchases, expenses, and private profits are stored in its own local SQLite database (`AppData\FabricationBilling\users\<owner_id>\steelcraft.db`) with **Windows DPAPI** protection for sensitive tokens & license state.
- **Daily Google Drive Cloud Backups:** Explicit **Sync to Cloud** uploads or updates one dated backup file per IST day (`steelcraft_backup_DD-MM-YYYY.json`) directly in the user's own Google Drive using the non-sensitive per-file `drive.file` scope.
- **Google Sign-In + 1-Click Trusted PC:** Loopback OAuth restores and focuses the desktop window automatically upon sign-in and remembers verified devices for 1-click sign-in.
- **Strict 1-Account = 1-Key = 1-Row Licensing & Validity Dashboard:** Authenticated session-derived Hostinger MySQL licensing (`Ed25519` signed offline keys) strictly binds each `SCFB-XXXX-XXXX-XXXX` key to one account, mobile number, and PC, displays a read-only **License & Validity** summary inside Admin Settings, and protects key re-issuance behind Admin-only 2FA emergency controls.
- **Indian GST Rule-46 & Clean Material Rate List:** Automated `CGST + SGST` vs `IGST` calculation, **38 unique Indian GST HSN/SAC standard codes** (plus manual-only custom entries and strict duplicate blocking across shared real HSN codes), and `4-Digit` / `6-Digit` turnover HSN modes.
- **Architectural A4 Print Engine & WhatsApp PDF Sharing:** `Shree Laxmi Classic` + multiple A4 PDF templates with UPI QR codes, Devanagari invocation support, and instant clipboard PDF copy for WhatsApp desktop sharing.
- **Offline Stamp & Signature Enhancer + Memory-Only OCR:** Built-in HTML5 Canvas background remover & ink enhancer (clean `< 500 KB` transparent PNG, EXIF stripped) plus 100% in-memory offline PDF/image bill scanning with zero cloud OCR storage.

---

## Distribution, Licensing & Policies

- **Licensed Desktop Distribution:** Windows desktop installer is provided directly to verified workshops upon activation (automatic updates via `electron-updater`).
- **Support & Grievance Contact:** `work.sp1290@gmail.com` • Phone / WhatsApp: `+91 98988 62306`
- **Privacy Policy:** https://dzicardz.com/steelcraft-updates/steelcraft-legal/privacy-policy.html
- **Terms of Service:** https://dzicardz.com/steelcraft-updates/steelcraft-legal/terms-of-service.html
