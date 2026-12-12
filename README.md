# Pomodony

**A calm Pomodoro timer for the Mac menu bar, with a hand-drawn bunny and a little 3D garden island that grows every time you focus.**

Version 1.1 · macOS 14 Sonoma or later · Apple silicon and Intel · free, offline, no account

## What it is

Pomodony is a focus timer that lives in your menu bar. You work for 25 minutes, take a short break, and after every fourth session take a longer one. That part is the classic Pomodoro method, and it works fine on its own.

The difference is what happens when you finish. Every focus session counts towards something: a plant on your calendar, a petal or a seed, a new item for your garden, a level for your bunny. Over days and weeks, a small floating island fills up with trees, lanterns, bridges and critters, each one earned by sitting down and doing the work. Nothing is for sale. The only way to grow the garden is to focus.

It's meant to be gentle. No streak-shaming, and no pop-ups begging you to come back.

## The timer
- **Focus, short break, long break:** 25, 5 and 15 minutes by default, with a long break every 4 sessions. You can change each one, and focus can be up to 2 hours.
- **Start breaks or focus automatically,** if you'd rather not click.
- **It keeps real time.** Close the lid, quit the app or restart the Mac, and a session in progress picks up where it left off. One that ended while the app was closed still counts.
- **Three ways to see it:** the menu-bar icon (with the time beside it, if you like), the main window, and a small floating timer that stays on top of everything.
- **Tasks:** keep a short to-do list and pick a focus task for the session.
- **Brown noise,** generated live, with its own volume slider.
- **A notification and a soft chime** when a phase ends.

## The bunny
An original, hand-drawn bunny sits beside the timer. It works when you work, naps on breaks and cheers when you finish. It also lives in your garden, where it wanders around, walks around anything in its way, and can wear outfits you collect.

## Rewards and collection
- **Garden Calendar:** every day you finish a session grows a plant on that day. You can see your month at a glance, with this week's and this month's totals and your streak.
- **Rewards after every session:** seeds, flowers, decorations, critters and petals, each revealed with a short animation. Rare finds get a calmer, special reveal.
- **Luck meter:** sessions without a rare raise your luck, so a dry spell never lasts forever.
- **Levels:** focus time levels up your bunny, and each level-up comes with a gift you choose.
- **Storage:** everything you own, sorted into plants, decor and creatures.
- **Shop:** spend petals on the things you're still missing. That includes a 14-piece Japanese garden with bamboo, stone lanterns, paper lanterns, a koi pond, a torii gate, an arched bridge, a tea house and more.
- **Collection sets:** complete a set to earn a one-off reward, like a flower arch for all five flower colours or a pagoda for the whole Japanese garden.

## The garden
A 3D, toon-shaded island floating in the sky. Drag to turn and tilt it, and scroll to zoom.
- **Edit mode:** place, move, rotate and resize anything you own, then Save or Cancel.
- **It's alive:** the bunny wanders, butterflies and other critters drop by, plants get thirsty and perk up after you focus, and water splashes.
- **Time of day:** sunrise, day, sunset and night, following your clock. Lanterns and windows light up after dark.
- **Weather:** the odd rainy day. It's random and fully offline, and your location is never used.
- **Garden photos:** save a picture of your island.
- **Garden ⚙:** camera, gentle spin when idle, and other garden options.

## Christmas, 1–31 December (new in 1.1)
- **Advent gift:** your first finished session each December day opens a festive gift.
- **Gift box:** every third December day in a row (days 3, 6, 9 and so on), a gift box opens too. It always holds something uncommon or rare.
- **Festive shelf** in the Shop, for anything you're still missing.
- **Nine festive items:**
  - a gingerbread house with glowing windows
  - a snowy Christmas tree with a star
  - string lights that twinkle at night
  - a snow globe
  - a gingerbread bunny
  - a candy carrot
  - three outfits for the bunny: a Santa hat, reindeer antlers and a knitted scarf
- **First snow:** collect all nine and you can dust the whole garden white, with a toggle in Garden ⚙.
- Festive items are yours to keep after December. The normal rewards and their odds don't change.

## Themes
Glassy, see-through windows with hand-drawn lettering, in four themes:
- **Onyx** (default): near-black glass, in monotone silver and grey
- **Midnight Garden:** deep plum and sage
- **Pink Buddy:** pastel pink glass, a light theme
- **Classic:** cobalt ink on cream, following macOS light and dark mode

Or choose **Match system** to switch between a light and a dark theme along with macOS.

## Shortcuts
- **Anywhere on your Mac:** **⌃⌥P** starts or pauses, and **⌃⌥F** shows or hides the floating timer. You can change them in Settings. They never fire while you're typing, and they need no extra permissions.
- **In the app:**
  - **Space** start or pause
  - **S** skip
  - **R** reset
  - **N** new task
  - **⌘1–⌘4** switch tabs
  - **E** edit the garden
  - **P** garden photo
  - **⌘,** Settings
  - **?** show them all

## Your data stays on your Mac
- No account, no sign-in, no tracking, and no network needed.
- Everything is saved in ~/Library/Application Support/Pomodony.
- **Settings → Data:**
  - **Back up…** saves everything to a single .pomodony file.
  - **Restore…** checks the file first and keeps a copy of your current data before replacing it.
  - **Reset everything…** asks twice and keeps a safety copy.
- Saved data from every earlier version loads as it is, so updating never loses your garden.

## Light on your Mac
The timer on its own uses very little. The garden is the heavy part, so it draws slowly when nothing is moving and stops drawing when it's hidden. After a minute off screen it frees its memory, and it comes back instantly. To make it lighter still, turn off **Garden ⚙ → Gentle spin when idle**.

## Install
1. Download Pomodony-1.1-mac.zip and double-click it to unzip.
2. Drag **Pomodony.app** into your **Applications** folder.
3. Open it. The first time, macOS will say it can't check the app for malware, because Pomodony isn't signed with a paid Apple developer certificate. Click **Done**, then go to **System Settings → Privacy & Security**, scroll down, and click **Open Anyway** next to Pomodony. You only need to do this once.
   - **On macOS 14:** right-click Pomodony, choose **Open**, then click **Open**.
   - **Still blocked?** In Terminal, run `xattr -dr com.apple.quarantine /Applications/Pomodony.app`
4. Allow notifications when asked, so you hear when a session ends.

**Updating from 1.0:** quit Pomodony, replace the old app in Applications with the new one, and open it. Your garden, history and settings carry over.

**Check the download (optional):** run `shasum -a 256 Pomodony-1.1-mac.zip`. It should print `a3a787f000e7fd8f1b03b4038db6ac00a1b7f0d67dad20873010f52cf86976f8`.

**Requirements:** macOS 14 Sonoma or later, on Apple silicon or Intel. About 15 MB on disk.

## Credits
- Designed and built with Claude.
- Lettering: Patrick Hand © 2010–2012 Patrick Wagesreiter, under the SIL Open Font License 1.1.
- All artwork, 3D models, sounds and code are original to Pomodony.
