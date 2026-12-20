# TMHI Pharmacy Stock-Movement & MOS Dashboard

Mfumo wa tovuti moja (HTML) unaoshirikisha data za vitengo vyote kupitia Firebase Firestore.

## Hatua za kuweka mfumo (mara moja tu)

1. **Firebase**: nenda https://console.firebase.google.com > Create project.
2. **Authentication** > Sign-in method > washa **Anonymous**.
3. **Firestore Database** > Create database.
4. Firestore > **Rules** > bandika yaliyomo ya `firestore.rules` > **Publish**.
5. Project settings > Your apps > **Web (</>)** > nakili `firebaseConfig`.
6. Fungua `firebase-config.js` na ubadilishe thamani za `PASTE_...` (au tumia hatua ya 9).
7. **GitHub**: weka faili hizi kwenye repo: `index.html`, `firebase-config.js` (README na rules ni hiari).
8. Repo > Settings > Pages > Source: **Deploy from branch** > `main` / root > Save. Link itatolewa (https://jina.github.io/repo/).
9. Mbadala: fungua link, ingia kama Admin > **Settings (Admin)** > sehemu 3 > weka config > **Pakua firebase-config.js** > ubadilishe faili la GitHub.

## Kuingia mara ya kwanza

Password za awali: Admin `ENOCK_ADMIN2026`, Main Store `STORE2026`, na za vitengo (EMD2026, IPD2026 ...).
**Zibadilishe mara moja** kwenye Settings (Admin).

## Tahadhari ya usalama

Password zinakaguliwa ndani ya kivinjari na zimehifadhiwa kwenye Firestore, na rules zinahitaji tu anonymous sign-in.
Hii inafaa kwa matumizi ya ndani, siyo kwa data nyeti sana. Kwa usalama kamili tumia Firebase Auth (Email/Password) na rules za kila jukumu.
