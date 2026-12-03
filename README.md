# Automatch

**Let Claude swipe Hinge, Tinder and Bumble on your own phone, with your rules and your approval.**

You plug your phone into your computer. Claude opens the app, reads each profile in full, scores it against the taste you wrote down, then likes or passes. It stops and asks you before every super-like and every message.

No bot account, no API, no jailbreak: Claude taps your real phone through [Pinky](https://github.com/DIYgod/pinky), and you watch every step.

![How it works](docs/images/how-it-works.png)

## What is in this repo

Two [agent skills](https://docs.claude.com/en/docs/claude-code/skills) (plain Markdown files that Claude reads):

| Skill | What it does |
| --- | --- |
| [`dating-swiper`](skills/dating-swiper/SKILL.md) | Reads each profile, scores it, likes or passes. Covers Hinge, Tinder and Bumble. |
| [`dating-openers`](skills/dating-openers/SKILL.md) | Drafts the comment sent with a like, and the replies to your matches, until a date. |

Plus two files you fill in: [`preferences.md`](skills/dating-swiper/preferences.md) (your taste) and [`calibration-log.md`](skills/dating-swiper/calibration-log.md) (what Claude learned from your corrections).

## What you need

- A computer: macOS 13+, Windows 10/11 or Linux.
- Your phone: iPhone (iOS 16+) or Android (10+), with the dating apps already logged in.
- [Claude Code](https://claude.com/claude-code) or Claude Desktop.
- [Pinky](https://github.com/DIYgod/pinky), free and open source. It is the tool that lets an AI agent use your phone while you watch. It is not mine; all credit to its author.

## Why Pinky

I tried four ways to let Claude use my iPhone before this one worked:

| Option | What happened |
| --- | --- |
| iPhone Mirroring | Not available where I live (France): the app quits. |
| WebDriverAgent with Xcode | Needs a working Apple developer account to sign the helper. Mine was closed. |
| Tapkit | Works without Xcode, but $49 per phone per month. |
| **Pinky** | Free, open source, no developer account, nothing to install on my iPhone. Set up in a few minutes. |

## Tutorial

### 1. Install Pinky and connect your phone

On a Mac:

```bash
brew install --cask diygod/tap/pinky
```

Or download it from the [Pinky releases](https://github.com/DIYgod/pinky/releases/latest) (Windows and Linux builds are there too).

Then plug your phone in with a cable and unlock it:

- **iPhone**: tap Trust, then turn on Developer Mode in Settings › Privacy & Security (the phone restarts). Xcode must be installed on the Mac, in a version recent enough for your iOS: Pinky uses a file that ships with it. You do not need a developer account. On iOS 27 nothing is installed on the phone; on iOS 17.4 to 26, Pinky installs a small helper app once.
- **Android**: turn on USB debugging in Developer options, then tap Allow.

If the Mac only sees the phone over Wi-Fi, unplug it and plug it back in.

Pinky is in pre-alpha and these steps change: follow the [Pinky README](https://github.com/DIYgod/pinky#readme) if something differs.

### 2. Connect Pinky to Claude

In Pinky, open **Settings › Agents** and click **Connect** next to Claude. This adds Pinky's tools to Claude and installs Pinky's own skill.

For Claude Code you can also do it by hand:

```bash
claude mcp add --scope user pinky -- pinkyctl mcp
```

### 3. Install the two skills

```bash
git clone https://github.com/best-trading-indicator-tools/automatch.git
cp -R automatch/skills/* ~/.claude/skills/
```

### 4. Tell Claude your type

Open Claude and say:

> Set up my dating preferences.

Claude asks you the questions in `preferences.md` and writes your answers: what you find attractive, your like threshold, your hard rules, your city, the tone of your messages. You can also edit the file yourself.

![Your preferences](docs/images/preferences.png)

### 5. The onboarding: teach Claude your taste (the important part)

This is what makes it work. Attraction is subjective, so Claude cannot guess your type: you show it, one profile at a time.

> Do my Hinge, calibration mode.

For each profile:

1. Claude reads everything and gives **its score out of 10**, the reasons, and its decision.
2. You give **your score out of 10** and say **why**: what you liked, what put you off.
3. Claude writes the rule your answer reveals into `preferences.md` and the log, straight away.

Do this on several dozen profiles. The "why" matters more than the score: "6, the photos are all indoors and she never smiles" teaches a rule, "6" teaches nothing.

![Calibration](docs/images/calibration.png)

**The score is yours.** A 7 for you is not a 7 for someone else. The scale only has to be consistent with itself: you set where "like" starts (7 for me), where "super-like" starts (8), and Claude learns what each number looks like from your answers.

**How my own onboarding went** (49 profiles, two rounds, one evening):

- **Round 1, 29 profiles.** Claude proposed like or pass with its reasons; I answered with my verdict, my score and why. After each answer it restated what it understood as a general rule, and I confirmed or corrected. It was bad at first: 3 of its first 4 "like" proposals were wrong. It was too generous, it ticked boxes instead of judging what I actually look at, and it stopped at the first photo.
- **It wanted to stop after 13 profiles. I said no.** It asked again after 29; I asked for 20 more. Do not let it cut the onboarding short.
- **Round 2, 20 profiles.** Now Claude gave its score first, with a numbered list of the flaws it counted. Same decision as me on 18 out of 20, score within one point on 15, no decision error on the last 8. Its two misses were profiles it passed that I would have liked.
- **After that**, I kept correcting it during normal sessions. Every correction still becomes a rule, so it keeps getting closer.

**Hard rules.** Some things are a no whatever the score, and you set those too. Mine, as an example:

- escort and commercial profiles (the skill has a list of signals and gives a risk level)
- people in Tinder Passport Mode, or with nothing in the profile showing they really live nearby
- too far from me
- outside my age range, or with kids

Yours will be different. Write them in `preferences.md`.

### 6. Let it run

> Do my Tinder, semi-auto.

Now Claude only stops for the profiles that matter:

![The decision](docs/images/decision.png)

- **Below your threshold, or a hard rule fails**: it passes and keeps a one-line log.
- **At or above your threshold**: it likes.
- **Top score, every criterion met**: it stops and shows you the profile with 3 comment drafts. You pick one, or say no.

Every 10 profiles or so you get a recap: how many seen, the likes with their score and reason, the passes grouped by reason. Say "stop" at any time, or press Stop in Pinky. You can also overrule it live ("pass", "rewind and like").

Tips from my sessions:

- Keep sessions to 20 or 30 profiles.
- Do not swipe by hand on the phone while Claude is working: cards disappear under it and it loses track.
- On Tinder, the Super Like button sends at once, with no message. Decide before Claude taps.
- On Hinge, a like with a comment gets noticed more than a plain like. Turn it on in `preferences.md` once you trust the drafts.
- The best photo is often the last one. Claude scrolls to the end of every profile before it decides; let it.
- If a call comes in mid-session, Claude reopens the app and carries on. If a profile vanished before it decided, it brings it back with Hinge's "Undo last skip".

### 7. Reply to your matches

> A match replied on Hinge, help me answer.

Claude reads the whole chat and the profile, then gives you 3 ranked drafts in the match's language. It sends only the one you approve.

![Openers](docs/images/openers.png)

## The three apps

| | Hinge | Tinder | Bumble |
| --- | --- | --- | --- |
| Profile layout | One long page, scroll down | Card stack, tap the right side for the next photo | One long page, scroll down |
| Like | Heart on a photo or prompt | Like button | Swipe right |
| Super-like | Rose (with a comment) | Super Like (sends at once, no text) | SuperSwipe |
| Good to know | Location and home town are different fields | Passport Mode, ads and Double Date cards in the stack | A reply countdown once a match writes first |

Claude reads the screen again before every tap, so it keeps working when an app moves a button.

**How tested each one is:** Hinge is where I did the onboarding and most sessions. Tinder has had several full sessions (about 190 cards on the first day). Bumble is the least tested: I used it mostly to read matches and draft replies, and Claude has only passed on profiles there, never liked. Expect it to feel its way on Bumble the first time.

## Safety rules built into the skills

- **Nothing is sent in your name without your OK.** Super-likes and messages always wait for you, on the exact text. Comments sent with a like wait too, unless you give a standing OK for them in `preferences.md`.
- **No purchases.** Pinky asks you before any payment anyway.
- **No passwords or codes.** Pinky hides them from Claude and hands the phone back to you.
- **No photos saved, no file about anyone.** The log holds rules, not people.
- **Written fields only.** A hard rule about a personal characteristic applies only when the profile states it. Claude never guesses it from a photo or a name.

## Read this before you use it

- **Dating apps forbid automation in their terms.** Your account can be limited or banned. The skills keep a human pace and keep you in the loop, but the risk is yours.
- **The people on the other side are real.** Use it to save time on sorting, not to send messages you would not write yourself.
- **Claude's scores are your taste, written down.** They are only as good as what you put in `preferences.md` and the corrections you give.
- **It is slow on purpose**: it reads every photo and every prompt before it decides.

## FAQ

**Does it work without Pinky?** No. The skills only describe what to do; Pinky is what taps the phone.

**Does it work with ChatGPT, Codex or Cursor?** Pinky works with any MCP agent, and the skills are plain Markdown. Copy them to `~/.agents/skills/` for agents that read that folder. I only tested with Claude.

**Does my data leave my computer?** The screenshots of the profiles go to the AI model you use, as in any chat with images. Nothing is sent to me, and this repo has no server.

**Can it run while I sleep?** It can, in the third mode (likes only). I do not recommend it before a few supervised sessions.

## License

MIT. Pinky is a separate project under Apache-2.0.
