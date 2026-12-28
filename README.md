# 🎭 Mafia Role Picker · تقسیم نقش مافیا

A mobile web app for dealing out secret roles in **Mafia**, the social deduction game that is a staple of Persian game nights. It replaces the physical deck of role cards: the narrator builds the deck on one phone, then hands it to each player in turn to draw a random role.

**▶ Open the app:** https://arman-ahmadi-1.github.io/mafia-role-picker/

The interface is in Persian (right-to-left) and is made for phone screens.

---

## Why

Our group plays with around 10 people, and we used to assign roles with printed cards. The cards needed shuffling, could be marked or mixed up, and had to be re-sorted for every scenario. This app does the same job with one phone, and every deal comes from a fresh random shuffle.

## How a game night works

1. **The narrator builds the deck.** Before the game, the narrator (also called the *god* or game runner) taps the roles they want. Tap a role once for each copy: three taps on *Simple Citizen* adds three simple citizens. Each role shows how many copies are in the deck, and its **−** button removes one. A bar pinned to the bottom of the screen always shows the citizen, mafia and total counts, next to the start button.
2. **Night falls.** All players put on their masks.
3. **Shuffle and start.** The narrator taps **بر زدن و شروع بازی** (*Shuffle and start*). The deck is shuffled at random.
4. **Each player draws a role.** The narrator holds the phone in front of each player in turn. The player taps the big **نمایش نقش من** (*Show my role*) button and sees their role on a red (Mafia) or blue (Citizen) card.
5. **Hide and pass.** The narrator taps **مخفی کن و نفر بعدی** (*Hide and next*) so the role is hidden before the next player. A counter at the top shows how many players have drawn so far (for example, *player 4 of 10*).
6. When the last player has seen their role, the app says that all roles are dealt. The narrator can reshuffle the same deck for the next hand in one tap, or go back and edit the deck.

## Features

- **Build any deck.** Choose any mix and number of roles, so you can play any scenario or your own house rules.
- **Fair shuffle.** Roles are shuffled with the Fisher–Yates algorithm before each game.
- **Compact role grid.** All roles fit on about two phone screens, each with its count and a **−** button to remove one copy.
- **Live deck summary.** A bar pinned to the bottom shows the team counts and total at all times. A full breakdown per role sits below the grid.
- **Undo and clear.** Remove the last role added, or empty the deck and start over.
- **Deck kept between hands.** After a deal, reshuffle the same deck in one tap. The deck is also remembered on the phone, so it's still there next time the page is opened.
- **Survives a refresh.** If the page reloads mid-deal, it picks up at the same player, with their role hidden.
- **One role at a time.** Only one role is on screen, and only after the player taps.
- **Role cards.** Each role has its own emoji, on a red card for Mafia roles and a blue card for Citizen roles.
- **Cancel guard.** Cancelling a game in progress asks for confirmation first.
- **No install and no account.** It is one static HTML file plus a font. The deck is saved only in the phone's browser, and nothing is sent anywhere.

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
