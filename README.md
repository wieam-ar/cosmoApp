# 🌌🫧 Cosmo Pop — A Cosmic Bubble Shooter Adventure!

**Cosmo Pop** is a vibrant, feel-good bubble shooter where elemental reactions, space cats, and satisfying pops come together in one cosmic arcade journey! 🚀✨

Built with Flutter and Flame, **Cosmo Pop** turns classic bubble-shooting into a colorful adventure packed with campaign levels, daily challenges, power-ups, and a charming crew of collectible cats.

---

## ✨ About Cosmo Pop

**Cosmo Pop** is a modern **Flutter + Flame game** designed to be playful, polished, and easy to pick up — with just enough strategy to keep every shot interesting 🪐💥

It delivers a smooth, juicy arcade experience featuring:

🌌 A Cosmic, Colorful Visual Identity  
🫧 Satisfying Bubble-Matching Gameplay  
🔥 Elemental Reactions That Change the Board  
🐈 A Crew of Space Cats with Special Abilities  
🗺️ 120 Campaign Levels to Conquer  
🎁 Daily Rewards, Spins, and Collectibles

Everything is crafted to feel **fun, fast, rewarding, and full of personality** 💖

---

## 🚀 Key Features

### 🫧 Classic Bubble Shooter, With a Cosmic Twist

- Aim, bounce, and pop bubbles across a board full of colorful cosmic chaos.
- Match **3 or more** bubbles to clear space and set up bigger combos.
- Swap your loaded bubble with the next one to plan the perfect shot.
- Smooth controls built for quick sessions or long puzzle-solving runs.

---

### 🔥 Elemental Reactions (The Good Kind of Trouble)

Turn a normal match into a spectacular one with elemental combos:

- 🔥 **BURN** — Fire meets Flora
- 💧 **STEAM** — Water meets Fire
- 🪨 **MUD** — Earth meets Water
- 🌱 **BLOOM** — Flora meets Earth

Mastering reactions is the key to clearing tricky boards and beating tougher encounters.

---

### 🗺️ Campaign, Arcade & Daily Challenges

- **120 campaign levels** with generated boards, goals, obstacles, and star ratings.
- **Arcade and Classic modes** for score-chasing and pure bubble-clearing fun.
- **Daily Challenge** with a fresh board that changes every day.
- **Boss encounters** with elemental shields — bring the right reaction, not a strongly worded email.

---

### 💥 Power-Ups, Boosters & Strategy

- Unlock and use powerful boosters like **Bomb**, **Rainbow**, **Lightning**, and **Rocket**.
- Some boosters need a target: tap or drag to the spot you want to hit.
- Use walls, reactions, and special bubbles to create smart chain clears.
- Complete level goals before you run out of moves or the bubbles reach the danger line.

---

### 🐈 Cats, Codex & Cosmic Rewards

- Collect a crew of adorable **space cats**, each with their own ability.
- Track discoveries in the **Codex** and claim research rewards.
- Enjoy **daily login gifts**, a **Lucky Spin**, hearts, coins, and a garden to grow.
- Customize your experience with settings for bubble size, difficulty, aiming style, audio, vibration, and colorblind-friendly bubble markers.

---

## 🛠 Tech & Architecture

Cosmo Pop is built using **modern Flutter & Dart practices** with Flame for real-time gameplay 💻✨

### 🧠 Architecture

| Layer | Description |
|---|---|
| Framework 🎨 | Flutter (Dart SDK `^3.13.4`) |
| Game Engine 🕹️ | Flame (`flame`, `flame_audio`) |
| State & Storage 💾 | `shared_preferences` for local progress and settings |
| Audio 🔊 | `audioplayers` / `flame_audio` for SFX and game audio |
| UI & Fonts ✍️ | Material 3, Google Fonts (`Lilita One`, `Baloo 2`) |
| Extras ⚙️ | `vibration`, `share_plus`, `in_app_purchase` (demo shop flow) |

---

### ⚙️ App Qualities

- ✅ **Colorful, Cosmic & Polished UI** 🌌
- ✅ **Smooth Flame-Powered Gameplay** 🕹️
- ✅ **Offline-Friendly Local Progress** 📴
- ✅ **Portrait-First Mobile Experience** 📱
- ✅ **Accessible Options (Colorblind Markers, Aim & Difficulty)** 🛡️
- ✅ **Fun for Quick Sessions or Long Runs** 🚀

---

## 📸 Screenshots

### 🌌 Splash & Home

| 🌌 Splash Screen | 🏠 Home Menu |
|---|---|
| ![Splash Screen](assets/assetsbubleit/splash.jpg) | ![Home Menu](assets/assetsbubleit/home.jpg) |

---

### 🎮 Levels & Gameplay

| 🗺️ Level Map | 🫧 Gameplay |
|---|---|
| ![Level Map](assets/assetsbubleit/level.jpg) | ![Gameplay](assets/assetsbubleit/startgame.jpg) |

---

## 🛠 Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/cosmoApp.git
cd cosmoApp
```

### 2️⃣ Install Dependencies

```bash
flutter pub get
```

### 3️⃣ Run the Application

```bash
flutter run
```

---

## 🧪 Useful Commands

```bash
dart format lib test
flutter analyze
flutter test
flutter build apk --debug
```

---

## 🗺️ Project Structure

```text
lib/
├── art/       Custom painters and game artwork
├── config/    Levels, bubbles, bosses, planets, and garden definitions
├── core/      App setup, persistence, audio, settings, and shared styles
├── game/      Flame game, gameplay logic, components, and overlays
├── screens/   Menus, map, shop, settings, rewards, and collections
└── widgets/   Reusable interface components

test/          Gameplay, progression, persistence, and widget tests
```

---

## 💾 Notes

- Progress, currencies, hearts, rewards, and settings are saved **locally on the device**.
- Local storage makes the game playable offline, but it is not a secure source of truth for real-world value.
- The coin packs in the shop are **demo-only** right now — no real-money purchases are completed.

---

## 🐈 Credits

Made with Flutter, Flame, a little bit of space dust, and an unreasonable number of bubbles.

**Aim carefully. Pop happily. Be nice to the cats.** 🌌🫧
