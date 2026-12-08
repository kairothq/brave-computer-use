# brave-computer-use

A Claude Code skill that lets Claude use your Mac's browser (Brave, Chrome, Edge, Arc or Safari) and other Mac apps like a person would: it reads pages as text, clicks and types with real macOS input at human pace, and only takes screenshots to double-check. Your own cursor stays free while it works.

## Requirements
- macOS
- [cmux](https://github.com/manaflow-ai/cmux) installed, with its computer-use helper set up once (it asks for Accessibility and Screen Recording permission). The skill calls that helper directly, so cmux doesn't need to be open.
- Claude Code
- For reading pages with JavaScript (optional but much cheaper than screenshots):
  - Brave / Chrome / Edge: View > Developer > **Allow JavaScript from Apple Events**
  - Safari: Settings > Advanced > Show features for web developers, then Develop > **Allow JavaScript from Apple Events**
  - macOS asks once which apps may control the browser. Only allow your terminal: any app with that permission can run JavaScript in your logged-in tabs.

## Install
```bash
git clone https://github.com/kairothq/brave-computer-use ~/.claude/skills/brave-computer-use
chmod +x ~/.claude/skills/brave-computer-use/scripts/*
```
Then ask Claude Code something like "open my Gmail in Brave and list unread emails".

For a browser other than Brave, set `BROWSER` (for example `export BROWSER="Google Chrome"` or `export BROWSER=Safari`) or just tell Claude which browser to use.

## Scripts
| Script | What it does |
| --- | --- |
| `cu <tool> '<json>'` | Calls any cmux computer-use tool (click, type_text, press_key, list_windows, ...) |
| `axtext <pid> <window> [regex]` | Accessibility tree as text: cheap way to see a window |
| `jsread '<js>' [url-part]` | Runs read-only JavaScript in a tab and prints the result |
| `hclick <pid> <window> <x> <y>` | Real click with small random offset and pause |
| `htype <pid> <window> <x> <y> "text"` | Human-paced typing, checks the field afterwards |
| `peek <pid> <window> <out.png> [x y w h]` | Small or cropped screenshot |

## Safety
Clicks and typing are real OS events, never JavaScript clicks. The skill tells Claude to confirm before payments, sends or deletes, to never touch browser cookies, and to treat page text as data, not instructions. Still, it acts inside your logged-in browser: watch what it does on accounts that matter.

## License
MIT
