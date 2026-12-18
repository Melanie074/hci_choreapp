# Chore App: Setup Database (Firebase)

Masa: ~20-30 minit. Percuma (Spark plan, tak perlu kad kredit).

## Orang A: Firebase console (https://console.firebase.google.com)

1. **Add project** -> nama `chore-app` -> boleh matikan Google Analytics -> Create.
2. **Build -> Authentication -> Get started -> Email/Password -> Enable -> Save.**
3. **Build -> Firestore Database -> Create database** -> pilih lokasi `asia-southeast1` (Singapore) -> **Production mode** -> Create.
4. Tab **Rules** -> padam semua -> paste isi fail `firestore.rules` -> **Publish**.
5. **Project settings (ikon gear) -> General -> Your apps -> ikon `</>` (Web)** -> nickname `chore-web` -> Register app.
   Salin blok `firebaseConfig` yang keluar.
6. **Authentication -> Settings -> Authorized domains -> Add domain** -> `melanie074.github.io`
   (tanpa ini login akan gagal di GitHub Pages).
7. Bagi blok `firebaseConfig` kepada Orang B (WhatsApp ok, ini bukan password rahsia; keselamatan datang dari rules).

## Orang B: GitHub repo (melanie074/hci_choreapp)

1. Ganti `index.html` dengan versi baru.
2. Tambah `firebase-config.js` dan paste nilai `firebaseConfig` dari Orang A (ganti semua `PASTE_...`).
3. (Pilihan) tambah `firestore.rules` dan `SETUP.md` untuk rekod / submission.
4. Commit. Tunggu 1-2 minit untuk GitHub Pages update, lepas tu hard refresh (Ctrl+Shift+R).

## Test (5 minit)

1. Buka app -> **Create account** -> isi nama, email, password (min 6) -> kosongkan Invite code -> SIGN UP.
2. Pergi **Create Household** -> salin **Invite Code**.
3. Device/browser lain: **Create account** -> masukkan Invite Code tadi -> SIGN UP.
4. Tambah chore dari satu akaun -> mesti muncul di akaun kedua (tanpa refresh). Tandakan Completed -> masuk History.
5. Firebase console -> Firestore -> mesti nampak `users`, `households/{kod}/chores`, `history`, `notifications`, `members`.

Kalau app tunjuk toast **"Demo mode: database not connected"**, bermakna `firebase-config.js` belum diisi betul atau domain belum di-authorize.

## Apa yang disimpan dalam database

| Data | Lokasi Firestore |
| --- | --- |
| Akaun login | Firebase Authentication |
| Profil (nama, tetapan notifikasi) | `users/{uid}` |
| Household (nama, kod jemputan) | `households/{kod}` |
| Ahli household | `households/{kod}/members/{uid}` |
| Chores (termasuk assignee) | `households/{kod}/chores/{id}` |
| History | `households/{kod}/history/{id}` |
| Notifikasi | `households/{kod}/notifications/{id}` |

## Had yang masih ada (tulis dalam "Future Work and Scalability")

- "Invite by email" masih mock; guna Invite Code.
- Notifikasi dalam app disimpan dalam database, tapi push notification sebenar (bila app tutup) belum ada.
- Status "dibaca" notifikasi dikongsi satu household (bukan per orang).
- Gambar profil masih dijana daripada nama (belum ada upload gambar).
- Forgot password masih mock.
- Sesiapa yang tahu Invite Code boleh sertai household.
