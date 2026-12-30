# Release notes

## 0.90f

2026-12-30

- Windows: FireBrick asks for administrator rights when it is started by hand too. Without them it ran but could set no filter.
- The "Filtering on, but no block prompts" notification no longer appears when no filter is in force.

## 0.90e

2026-12-30

- New text beside the Ko-fi button, in every language.

## 0.90d

2026-12-30

- The Ko-fi button moved from the header of the About page to its text, with the cup on it.

## 0.90c

2026-12-27

- World Map left open kept a whole processor core busy after the window was closed to the tray. A hidden or minimized window now draws nothing, and its page stops polling until it is opened again.

## 0.90b

2026-12-26

- Address lists in Auto Protection: FireHOL, CyberCrime Tracker, StopForumSpam, Tor exits. Each can block or ask, in, out or both ways, updated daily or weekly.
- The `data` folder is sorted into subfolders. The first start moves the old files.
- The daily text logs went from beside the exe to `data\logs`, and *Remove FireBrick* takes them too.

## 0.90a

2026-12-26

- First Linux packages, experimental: Ubuntu and Debian, amd64 and arm64. The arm64 one is untested.
- Game mode: no questions while a game covers the screen. The game and what belongs to it get out, everything else new stays blocked, and a window sums it up afterwards.
- A permit is held back when the wrong program started the tool, Word starting PowerShell for example. FireBrick asks again for that run.
- Domain names in a rule: `www.example.com`, `*.example.com`.
- Rules for home or public networks only. A new network is public.
- Export and import carry the settings too.
- Detection, on a new Settings tab: phone-home connections, unusual uploads, DNS tunnels and made-up domains, failed sign-ins from the Security log.
- Block for local name lookups (LLMNR, NetBIOS, mDNS).
- Ports: a *Reachable* tab with what other machines get to under the present rules.
- Documentation in English and Hungarian.
- Less processor time while idle.

## 0.89c

2026-12-26

- Ports page: Allow or Block for every program, exceptions per program, conflicts, and a dictionary of what each port is for.

## 0.89b

2026-12-25

- DNS blocking with hosts, adblock and plain domain lists, and domains of your own.

## 0.89a

2026-12-25

First public version.
