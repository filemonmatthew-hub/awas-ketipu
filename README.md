# Awas Ketipu!

![cover](docs/cover.webp)

**[Play in the browser](https://www.filemon-portofolio.my.id/games/awas-ketipu.html)** | **[Play on itch.io](https://dragoanza.itch.io/awas-ketipu)** | **[Download for Android](https://github.com/filemonmatthew-hub/awas-ketipu/raw/main/AwasKetipu.apk)** (Android 7+)

A scam-spotting game: protect Grandma's phone by checking each chat against her phone book, notes, official sites and bank records before her finger reaches the reply button. The UI is in Indonesian.

- 12 days, 4 bosses, daily challenge and endless mode
- 200 written chats plus generated look-alikes
- Online leaderboard for the endless mode: optional Google login, one locked nickname per account (Supabase). Everything else works offline
- One HTML file, works offline

Open `index.html` to play.

## Leaderboard and login
Playing needs no account. To appear on the online top 20 for the endless mode, players sign in with Google and pick one nickname. Nicknames are unique and locked, and only the best score per account is shown. The same account works in Last Sorter, Kang Parkir Legend, Warung Madura 24 Jam, Awas Ketipu!, Penjaga Kos Berhantu and Bengkel Kenangan.

- Sign-in happens in the browser at [filemon-portofolio.my.id/masuk](https://www.filemon-portofolio.my.id/masuk), so it also works from the Android app. The game never sees the Google session, only its own random key.
- Players can delete their account and scores on that page. What is stored: [privacy page](https://www.filemon-portofolio.my.id/privasi) (Indonesian).
- Built with Supabase Auth and Postgres. Schema and security rules are in `supabase/leaderboard.sql`; the key in the game is a publishable key.

## Android build
`KEYSTORE=/path/key.keystore KEYSTORE_PASS=... android/build.sh`

Built with AI assistance (Claude).
