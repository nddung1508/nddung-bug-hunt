# nddung-bug-hunt

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Claude Code skill](https://img.shields.io/badge/Claude_Code-skill-D97757?logo=claude&logoColor=white)](https://claude.com/claude-code)
[![Android and Android TV](https://img.shields.io/badge/Android_%7C_Android_TV-3DDC84?logo=android&logoColor=white)](#what-it-checks)

![Five steps: prepare, skip known bugs, drive the app, confirm, report.](assets/flow.svg)

A [Claude Code](https://claude.com/claude-code) skill that looks for UI bugs in Android and Android TV apps. It opens your debug app in several [apksim](https://github.com/aglose/apksim) windows, follows a different user flow in each, and reports the bugs it can prove. It never fixes anything unless you ask.

## Install

You need a Mac with apksim and Python 3.

```bash
git clone https://github.com/nddung1508/nddung-bug-hunt.git ~/.claude/skills/nddung-bug-hunt
```

## Use it

Run it inside your Android project, once there is a working debug build:

| Prompt | What it does |
| --- | --- |
| `/nddung-bug-hunt 4 phone` | Four phone windows |
| `/nddung-bug-hunt 4 tablet` | Four tablet windows, rotation included |
| `/nddung-bug-hunt 4 androidtv` | Four Android TV windows, driven with the remote |
| `/nddung-bug-hunt 2 phone search` | Two phone windows, search only |
| `/nddung-bug-hunt` | Two windows: Android TV for a TV app, tablet for any other |

The number is how many windows to open: 2 if you leave it out, 4 at most. You can also name the branch. The order doesn't matter.

## What it checks

| Phone and tablet | Android TV |
| --- | --- |
| Tab, scroll position, filter and text kept after rotating | Focus always visible, and never stuck |
| Content hidden by the bottom bar, mini player or floating button | Focus moves where you'd expect |
| Empty, error and paywall states centred and not clipped | Focus returns to the same item after Back |
| Text readable over images and video | Clipped states and unreadable text |

A bug is reported only if it was seen twice or measured, and no open pull request already fixes it.

## Safety

- It stops and asks you at any terms, consent or login screen.
- If an account is signed in, it only browses: no likes, purchases, comments or edits.
- It creates no tickets or pull requests unless you ask.

## Limits

apksim can't show web pages inside the app, Google Play services, the camera or protected video, so those need a real device.

## My other skills

[nddung-decide-measure](https://github.com/nddung1508/nddung-decide-measure) helps you decide what to build before coding, and check whether it worked after.

## Licence

[MIT](LICENSE). Written with Claude Code.
