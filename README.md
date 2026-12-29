# 🎭 Mafia Role Picker · تقسیم نقش مافیا

A mobile web app for dealing out secret roles in **Mafia**, the social deduction game that is a staple of Persian game nights. It replaces the physical deck of role cards: the narrator builds the deck on one phone, then hands it to each player in turn to draw a random role.

**▶ Open the app:** https://arman-ahmadi-1.github.io/mafia-role-picker/

The interface is in Persian (right-to-left) and is made for phone screens.

---

## Why

Our group plays with around 10 people, and we used to assign roles with printed cards. The cards needed shuffling, could be marked or mixed up, and had to be re-sorted for every scenario. This app does the same job with one phone, and every deal comes from a fresh random shuffle.

## How a game night works

1. **The narrator picks a mode.** When the app opens, it asks whether to play **با اسم بازیکن‌ها** (*with player names*) or **بدون اسم** (*without names*). Without names, the app works as it always has: each player taps a button to see their role, and there is no names list at the end. The mode can be changed later from the top of the deck screen.
2. **The narrator builds the deck.** Before the game, the narrator (also called the *god* or game runner) taps the roles they want. Tap a role once for each copy: three taps on *Simple Citizen* adds three simple citizens. Each role shows how many copies are in the deck, and its **−** button removes one. A bar pinned to the bottom of the screen always shows the citizen, mafia and total counts, next to the start button.
3. **The narrator enters the players' names** (with names only). After tapping **شروع بازی** (*Start game*), the narrator types one name per role, in seating order. The names are remembered on the phone for the next hand.
4. **Night falls.** All players put on their masks. The deck is shuffled at random.
5. **Each player draws a role.** With names, the app shows the next player's name, and the narrator holds the phone in front of that player, who taps the card back. Without names, the narrator goes around the circle and each player taps **نمایش نقش من** (*Show my role*). Either way, the player sees their role and its emoji on a red (Mafia) or blue (Citizen) card.
6. **Hide and pass.** The narrator taps **مخفی کن و نفر بعدی** (*Hide and next*) so the role is hidden before the next player. A counter at the top shows how many players have drawn so far (for example, *player 4 of 10*).
7. **The narrator gets the list** (with names only). When the last player has seen their role, the app says that all roles are dealt. The narrator taps **فهرست نقش‌ها** (*List of roles*) and confirms, to see who got which role. The list can be copied or shared, for example into Notes or Telegram. It stays in the app until the next deal ends.
8. **Next hand.** The narrator can reshuffle the same deck and names in one tap, or go back and edit the deck.

## Features

- **Build any deck.** Choose any mix and number of roles, so you can play any scenario or your own house rules.
- **Fair shuffle.** Roles are shuffled with the Fisher–Yates algorithm before each game.
- **Compact role grid.** All roles fit on about two phone screens, each with its count and a **−** button to remove one copy.
- **Live deck summary.** A bar pinned to the bottom shows the team counts and total at all times. A full breakdown per role sits below the grid.
- **Undo and clear.** Remove the last role added, or empty the deck and start over.
- **With or without names.** Choose at the start: deal name by name, or play without names exactly as the app always worked.
- **Player names.** Roles are dealt name by name in seating order, and the names are remembered on the phone for next time.
- **Narrator's list.** With names, the deal ends with a list of who got which role, behind a confirmation step, with copy and share buttons. It is grouped by team: the Mafia team first, led by the Don or Boss, then the Citizen team, with simple roles at the end of each team.
- **Deck kept between hands.** After a deal, reshuffle the same deck in one tap. The deck is also remembered on the phone, so it's still there next time the page is opened.
- **Survives a refresh.** If the page reloads mid-deal, it picks up at the same player, with their role hidden.
- **One role at a time.** Only one role is on screen, and only after the player taps.
- **Role cards.** Each role has its own emoji, on a red card for Mafia roles and a blue card for Citizen roles.
- **Cancel guard.** Cancelling a game in progress asks for confirmation first.
- **No install and no account.** It is one static HTML file plus a font. The deck, names and last list are saved only in the phone's browser, and nothing is sent anywhere.

## Supported scenarios

The roles in the app cover these popular scenarios:

| Persian | English |
|---|---|
| بازپرس | Investigator |
| نماینده | Representative |
| کاپو | Capo |
| تکاور | Commando |
| دادستان | Prosecutor |

## Roles

### Citizen team · تیم شهروند

| Persian | English |
|---|---|
| شهروند ساده | Simple Citizen |
| زره‌ساز | Armorsmith |
| کارآگاه | Detective |
| عطار | Herbalist |
| وارث | Heir |
| کدخدا | Village Chief |
| مظنون | Suspect |
| بازپرس | Investigator |
| محقق | Researcher |
| دکتر | Doctor |
| روئین‌تن | Invulnerable |
| تک‌تیرانداز | Sniper |
| نگهبان | Guard |
| تکاور | Commando |
| تفنگ‌دار | Gunner |
| مین‌گذار | Minelayer |
| وکیل | Lawyer |
| محافظ | Bodyguard |
| راهنما | Guide |
| پناه‌بان | Shelter Keeper |
| دادستان | Prosecutor |

### Mafia team · تیم مافیا

| Persian | English |
|---|---|
| مافیا ساده | Simple Mafia |
| دن مافیا | Don |
| جادوگر | Sorcerer |
| جلاد | Executioner |
| خبرچین | Informant |
| رئیس مافیا | Mafia Boss |
| شیاد | Swindler |
| ناتو | Trickster |
| گروگان‌گیر | Hostage Taker |
| هکر | Hacker |
| یاغی | Outlaw |
| تردست | Illusionist |
| نابودگر | Destroyer |

## Running it locally

The app has no dependencies or build step. Clone the repo and open `index.html` in any browser:

```bash
git clone https://github.com/Arman-Ahmadi-1/mafia-role-picker.git
cd mafia-role-picker
open index.html   # macOS. On other systems, open the file in a browser.
```

**Tip:** to use it like an app on your phone, open the live link and choose *Add to Home Screen* from the browser's share menu.

## Adding a role

All roles are listed in the `ROLES` list near the top of the script in `index.html`. Add one line in the citizen or mafia part of the list:

```js
{ name: "نام نقش", team: "citizen", emoji: "🧭" },
{ name: "نام نقش", team: "mafia", emoji: "🎩" },
```

`team` is `"citizen"` or `"mafia"`. It decides which grid the role appears in, which team it's counted in and the colour of its card. `emoji` is the picture shown on the player's role card. Roles appear on screen in the order of the list.

## Built with

Plain HTML, CSS and JavaScript in a single file, with no frameworks. Hosted on GitHub Pages.

The Persian text uses the [Vazirmatn](https://github.com/rastikerdar/vazirmatn) font by Saber Rastikerdar, stored in `fonts/` under the [SIL Open Font License 1.1](fonts/OFL.txt).
