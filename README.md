# NoPop Piano Tiles (Android)

**The first NoPop game.** A touch-first Piano Tiles game for Android: tap the
falling black tiles to play real songs, and **press & hold the long tiles**
— even a short press counts, holding longer scores more. Built as a tiny native Java WebView wrapper around a single
self-contained HTML5 game (`app/src/main/assets/index.html`).

## The NoPop promise

> **No ads. No popups. Just play.**

NoPop games are **free and ad-free** — no ad banners, no popups in the middle
of your game, no accounts, no energy timers, and no network needed. They work
fully **offline** and never interrupt play to sell you something. Piano Tiles
is the first NoPop game; every NoPop title keeps this promise.

![Version](https://img.shields.io/badge/version-3.1-blue) ![minSdk](https://img.shields.io/badge/minSdk-24-green) ![targetSdk](https://img.shields.io/badge/targetSdk-34-green)

## Features

- **70 fast songs in 7 levels** (10 per level) — fast numbers only; the
  slow beginner/folk ballads were removed in v3.0. Play-Store-style level
  menu with **search/filter** by title or style (try "Soda Pop" or
  "Khaleeji"). Finish any song in a level to unlock the next level
  (locked levels are greyed out with a lock). Each song earns up to
  ★★★ — finishing earns 1 star, a best combo covering ≥50% of the song
  earns 2, ≥85% earns 3. Progress, stars, completions and per-song best
  scores are saved on-device; songs can be replayed any time.

  | Level | Songs |
  |---|---|
| Level 1 · Trending Fast 🔥 | Soda Pop (Tribute), Takedown (Tribute), K-Pop Glow (Original), Latin Fiesta (Original), Khaleeji Groove (Original), Bollywood Sparkle (Original), Afrobeats Bounce (Original), EDM Festival Lights (Original), Hyperpop Candy Cloud (Original), Jersey Club Bounce (Original) |
| Level 2 · Fast Legends ⚡ | Für Elise, Turkish March, Moonlight Sonata, Minuet in G, Habanera, Korobeiniki, Bella Ciao, La Cucaracha, When the Saints Go Marching In, Yankee Doodle |
| Level 3 · Pop Rush 🎧 | Paper Plane (Original), Coral Bay (Original), Mountain Echo (Original), Firefly Dance (Original), Midnight Metro (Original), Velvet Storm (Original), Crystal Falls (Original), Neon Alley (Original), Desert Wind (Original), Emerald Lights (Original) |
| Level 4 · Power & Street 💥 | Thunder Run (Original), Dragon Flight (Original), Diamond Rush (Original), Phantom Waltz (Original), Solar Flare (Original), Ultraviolet (Original), Phonk Drift (Original), Drill City Nights (Original), Synthwave Sunset (Original), Country Pop Highway (Original) |
| Level 5 · Asia Pop 🌏 originals | Seoul Starlight (Original), Busan Breeze (Original), Tokyo Neon (Original), Osaka Arcade (Original), Shanghai Skyline (Original), Taipei Bubble Tea (Original), Bangkok Pulse (Original), Jakarta Wave (Original), Manila Sunset (Original), Andes Flute (Original) |
| Level 6 · Latin & Afro 🌎 originals | Havana Fiesta (Original), Rio Carnival Beat (Original), Mexico City Glow (Original), Lagos Bounce (Original), Accra Highlife (Original), Nairobi Sunrise (Original), Cape Town Groove (Original), Kingston Breeze (Original), Reggaeton Sol (Original), Amapiano Waves (Original) |
| Level 7 · Middle East, Bollywood & Folk 🕌 | Dubai Nights (Original), Abu Dhabi Pearl (Original), Riyadh Rose (Original), Cairo Moon (Original), Istanbul Breeze (Original), Delhi Dhol Beat (Original), Kerala Monsoon (Original), Punjab Party (Original), Celtic Meadow (Original), Sahara Caravan (Original) |

  **"Soda Pop (Tribute)"** opens Level 1 as the featured track: an
  original bubbly K-pop boy-band-style melody written for this game —
  a tribute in spirit only, **not** the copyrighted film song. The same
  applies to "Takedown (Tribute)". All other trending-style tracks are
  likewise originals with original titles; the remaining melodies are
  public-domain fast legends. No copyrighted hit melodies are used.
  Existing progress is preserved by song id for retained songs (removed
  slow songs are ignored; unlocks clamp to 7 levels and re-derive from
  completions).
- **Speed-run gameplay (v3.0)**: there is no speed picker. Every song
  starts at **2x speed** and escalates within the same song —
  **2x → 3x → 4x → 5x** by song-progress quarters, ramping smoothly,
  with the current multiplier in the corner HUD (⚡2x…⚡5x). 1x reference
  is 160 px/s on a 700 px-tall board, so stages run 320/480/640/800 px/s.
- **5-second break**: finishing a song shows stars, then a 5-second
  break countdown to the next song (or first song of the next level),
  which then starts automatically. Tap **Start now** to skip the break
  or **Cancel · Levels & songs** for the menu. The last catalogue song
  returns you to replay/menu instead of auto-advancing.
- **Long tiles**: sustained notes — and consecutive repeats of the same note —
  become long press-and-hold tiles. The note sustains while you hold, the tile
  fills with a gradient, and you score ticks while holding plus a completion
  bonus for a full hold (~85%+). Long tiles are forgiving: letting go early —
  even after a short press — never ends the song; the tile counts as hit and
  scores a partial bonus in proportion to how much was held. Only a long tile
  that is never pressed at all can be missed. Can be switched
  off in the menu ("tap every note" mode).
- **Background beats (v3.1)**: every song gets a synthesized backing
  score — kick, hat, snare/shaker, bass line, plus chord pad and
  arpeggio as the speed stages rise. Patterns follow the song's style:
  four-on-the-floor K-pop/EDM, syncopated Latin, Khaleeji/Arabic
  (hijaz) rhythm, Bollywood dhol-style, Afrobeats bounce, and a light
  accompaniment for Fast Legends. Tempo lifts gently (+4 BPM per stage)
  and layers build at 3x/4x/5x. No audio files — all Web Audio,
  offline, mixed under the piano notes. Toggle **Background beats**
  on/off in the menu or pause screen (default on, remembered); the
  sound button mutes everything.
- **Look & feel**: dark stage gradient, glossy black rounded tiles, lane
  dividers, glowing hold tiles, song-list menu, full-height board with
  no bottom key strip, small dimmed corner HUD
  (score + combo + ⚡speed) — no popups in the middle during play.
- **True multi-touch**: hold a long tile with one thumb, tap with the other.
  Per-pointer tracking, instant taps, generous thumb tolerance, no zoom /
  scroll / pull-to-refresh, haptic feedback, audio unlock on first touch.
- Synthesized piano tones (Web Audio, no audio files), combo multiplier,
  pause, best score saved on-device. Desktop keyboard lane keys and
  arrow keys still work silently (no on-screen letter labels);
  `P`/`Esc` pause, `Space` start.

## Project layout

```
piano-tiles-android/
├── README.md
├── .gitignore
├── build-apk.sh                  # command-line build (no Gradle needed)
└── app/src/main/
    ├── AndroidManifest.xml       # package com.minhas.pianotiles, v3.1 (code 10)
    ├── assets/index.html         # the whole game (HTML/CSS/JS, no dependencies)
    ├── java/com/minhas/pianotiles/MainActivity.java   # WebView wrapper
    └── res/mipmap-*/ic_launcher.png
```

## Build the APK

No Gradle/Android Studio required — just a JDK 17 and Android SDK
build-tools 34 + platform 34:

```bash
export JAVA_HOME=/path/to/jdk-17
export ANDROID_SDK_ROOT=/path/to/android-sdk   # contains build-tools/34.0.0 and platforms/android-34
./build-apk.sh
# -> build/PianoTiles-v3.1.apk
```

The script compiles resources with `aapt2`, compiles the Java source with
`javac`, dexes with `d8`, packages with `aapt2 link`, zipaligns, and signs.
By default it creates/uses a **local debug keystore** (`debug.keystore`,
git-ignored — never commit it) so the APK can be sideloaded. For a release
build, point `KEYSTORE`, `KEY_ALIAS`, `KEYSTORE_PASS` and `KEY_PASS` at your
own release keystore:

```bash
KEYSTORE=~/release.keystore KEY_ALIAS=myalias \
KEYSTORE_PASS=... KEY_PASS=... ./build-apk.sh
```

Alternatively, open the folder in Android Studio and import `app/` as a module,
or just open `app/src/main/assets/index.html` in any browser to play/test the
game without building.

## Install

Copy `PianoTiles-v3.1.apk` to the phone and open it. Because it is
debug-signed (sideload build), Android will ask you to allow installs from
your file manager/browser once. It installs over earlier versions (same package,
higher version code).

## How to play

1. Pick a song from an unlocked level and long-tile mode, then tap
   **Play**. Level 1 opens with the featured "Soda Pop (Tribute)".
   Finishing any song in a level unlocks the next one.
2. Tap each black tile before it slips off the bottom — every tap plays
   the next note. Speed starts at **2x** and ramps **3x → 4x → 5x**
   as the song progresses; watch the ⚡ indicator in the corner HUD.
3. **Long tiles** (teal outline + chevrons): press and hold to fill them
   for the full bonus — but even a short press counts. Releasing early
   never stops the song; you just score a partial bonus for the part
   you held.
4. Tapping white space or missing a tile entirely ends the run. Reach
   the last tile to complete the song and earn stars, take the
   **5-second break**, and the next song/level starts automatically
   (or tap **Start now** / **Cancel**).

## Notes

- The catalogue is fast numbers only (70 songs): public-domain fast
  legends plus original trending-style tracks, including the original
  "Soda Pop (Tribute)" and "Takedown (Tribute)" melodies. No
  copyrighted melodies are used.
  Note sequences are encoded in the `SONGS` table in `index.html` as
  `[MIDI note, beats]` — add your own song by adding an entry there and
  its key to a level's `songs` list in the `LEVELS` table.
- APKs are intentionally **not** committed to the repo (see `.gitignore`);
  attach built APKs to GitHub Releases instead.

## Song list (70 fast songs)

### Level 1 · Trending Fast 🔥

| # | Song | Style / source | Difficulty | Notes |
|---|---|---|---|---|
| 1 | Soda Pop (Tribute) | Original · bubbly K-pop boy-band style · featured | ★★★★★ | 64 |
| 2 | Takedown (Tribute) | Original K-pop-style battle track | ★★★★★ | 63 |
| 3 | K-Pop Glow (Original) | Original · K-pop style | ★★★★★ | 55 |
| 4 | Latin Fiesta (Original) | Original · Latin pop style | ★★★★★ | 54 |
| 5 | Khaleeji Groove (Original) | Original · Arabic/Khaleeji style | ★★★★★ | 52 |
| 6 | Bollywood Sparkle (Original) | Original · Bollywood style | ★★★★★ | 54 |
| 7 | Afrobeats Bounce (Original) | Original · Afrobeats style | ★★★★ | 46 |
| 8 | EDM Festival Lights (Original) | Original · EDM style | ★★★★★ | 72 |
| 9 | Hyperpop Candy Cloud (Original) | Original · hyperpop style | ★★★★★ | 76 |
| 10 | Jersey Club Bounce (Original) | Original · Jersey club style | ★★★★★ | 80 |

### Level 2 · Fast Legends ⚡

| # | Song | Style / source | Difficulty | Notes |
|---|---|---|---|---|
| 1 | Für Elise | Beethoven | ★★★★ | 35 |
| 2 | Turkish March | Mozart · simplified opening | ★★★★ | 38 |
| 3 | Moonlight Sonata | Beethoven · simplified arpeggios | ★★★★ | 32 |
| 4 | Minuet in G | Petzold (Notebook for Anna Magdalena) | ★★★ | 33 |
| 5 | Habanera | Bizet · Carmen, simplified | ★★★★ | 26 |
| 6 | Korobeiniki | Russia · traditional folk | ★★★★ | 36 |
| 7 | Bella Ciao | Italy · traditional folk | ★★★★ | 69 |
| 8 | La Cucaracha | Mexico · Spanish folk | ★★ | 42 |
| 9 | When the Saints Go Marching In | Traditional | ★★ | 32 |
| 10 | Yankee Doodle | Traditional · simplified | ★★★ | 26 |

### Level 3 · Pop Rush 🎧

| # | Song | Style / source | Difficulty | Notes |
|---|---|---|---|---|
| 1 | Paper Plane (Original) | Original · indie pop | ★★★ | 60 |
| 2 | Coral Bay (Original) | Original · tropical house style | ★★★ | 56 |
| 3 | Mountain Echo (Original) | Original · folk pop | ★★★ | 60 |
| 4 | Firefly Dance (Original) | Original · dream pop | ★★★ | 60 |
| 5 | Midnight Metro (Original) | Original · synth pop | ★★★★ | 72 |
| 6 | Velvet Storm (Original) | Original · alt pop | ★★★★ | 64 |
| 7 | Crystal Falls (Original) | Original · cinematic piano | ★★★★ | 68 |
| 8 | Neon Alley (Original) | Original · synthwave style | ★★★★ | 72 |
| 9 | Desert Wind (Original) | Original · cinematic | ★★★★ | 64 |
| 10 | Emerald Lights (Original) | Original · dance pop | ★★★★ | 64 |

### Level 4 · Power & Street 💥

| # | Song | Style / source | Difficulty | Notes |
|---|---|---|---|---|
| 1 | Thunder Run (Original) | Original · battle pop | ★★★★★ | 72 |
| 2 | Dragon Flight (Original) | Original · epic pop | ★★★★★ | 80 |
| 3 | Diamond Rush (Original) | Original · hyper pop style | ★★★★★ | 76 |
| 4 | Phantom Waltz (Original) | Original · dark waltz | ★★★★★ | 72 |
| 5 | Solar Flare (Original) | Original · EDM style | ★★★★★ | 80 |
| 6 | Ultraviolet (Original) | Original · future bass style | ★★★★★ | 80 |
| 7 | Phonk Drift (Original) | Original · phonk style | ★★★★★ | 76 |
| 8 | Drill City Nights (Original) | Original · drill style | ★★★★★ | 76 |
| 9 | Synthwave Sunset (Original) | Original · synthwave style | ★★★★ | 64 |
| 10 | Country Pop Highway (Original) | Original · country pop style | ★★★★ | 68 |

### Level 5 · Asia Pop 🌏 originals

| # | Song | Style / source | Difficulty | Notes |
|---|---|---|---|---|
| 1 | Seoul Starlight (Original) | Original · K-pop style | ★★★★★ | 76 |
| 2 | Busan Breeze (Original) | Original · K-pop style | ★★★★ | 72 |
| 3 | Tokyo Neon (Original) | Original · J-pop style | ★★★★★ | 76 |
| 4 | Osaka Arcade (Original) | Original · J-pop / city pop style | ★★★★★ | 80 |
| 5 | Shanghai Skyline (Original) | Original · C-pop style | ★★★★ | 68 |
| 6 | Taipei Bubble Tea (Original) | Original · Mandopop style | ★★★★ | 64 |
| 7 | Bangkok Pulse (Original) | Original · T-pop style | ★★★★★ | 72 |
| 8 | Jakarta Wave (Original) | Original · Indo pop style | ★★★★ | 64 |
| 9 | Manila Sunset (Original) | Original · P-pop style | ★★★★ | 72 |
| 10 | Andes Flute (Original) | Original · Andean folk style | ★★★ | 56 |

### Level 6 · Latin & Afro 🌎 originals

| # | Song | Style / source | Difficulty | Notes |
|---|---|---|---|---|
| 1 | Havana Fiesta (Original) | Original · Latin / salsa style | ★★★★★ | 80 |
| 2 | Rio Carnival Beat (Original) | Original · Brazilian funk style | ★★★★★ | 80 |
| 3 | Mexico City Glow (Original) | Original · regional Mexican pop style | ★★★★ | 68 |
| 4 | Lagos Bounce (Original) | Original · Afrobeats style | ★★★★★ | 72 |
| 5 | Accra Highlife (Original) | Original · highlife style | ★★★★ | 64 |
| 6 | Nairobi Sunrise (Original) | Original · Afro-pop style | ★★★★ | 72 |
| 7 | Cape Town Groove (Original) | Original · amapiano style | ★★★★★ | 72 |
| 8 | Kingston Breeze (Original) | Original · dancehall style | ★★★★ | 64 |
| 9 | Reggaeton Sol (Original) | Original · reggaeton style | ★★★★★ | 76 |
| 10 | Amapiano Waves (Original) | Original · amapiano style | ★★★★★ | 72 |

### Level 7 · Middle East, Bollywood & Folk 🕌

| # | Song | Style / source | Difficulty | Notes |
|---|---|---|---|---|
| 1 | Dubai Nights (Original) | Original · Khaleeji pop style | ★★★★★ | 80 |
| 2 | Abu Dhabi Pearl (Original) | Original · Khaleeji style | ★★★★ | 72 |
| 3 | Riyadh Rose (Original) | Original · Arabic pop style | ★★★★★ | 80 |
| 4 | Cairo Moon (Original) | Original · Arabic pop style | ★★★★ | 72 |
| 5 | Istanbul Breeze (Original) | Original · Turkish pop style | ★★★★★ | 80 |
| 6 | Delhi Dhol Beat (Original) | Original · Bollywood dance style | ★★★★★ | 80 |
| 7 | Kerala Monsoon (Original) | Original · Malayalam film style | ★★★★ | 64 |
| 8 | Punjab Party (Original) | Original · Punjabi pop style | ★★★★★ | 72 |
| 9 | Celtic Meadow (Original) | Original · Irish folk style | ★★★ | 60 |
| 10 | Sahara Caravan (Original) | Original · North African folk style | ★★★★ | 72 |
