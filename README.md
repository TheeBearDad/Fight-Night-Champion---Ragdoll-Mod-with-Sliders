# FNC Knockout Mod

Ragdoll knockouts for **Fight Night Champion** on PC, with real weight behind them. Boxers drop, whip
into the canvas and hang on the ropes instead of playing the same canned animations.

**Version 0.21. This is a work in progress.** The knockouts are still being tuned. Most falls look good,
some will look odd. I will continue to work on it.

It is an add-on for [FNC Reborn - TU2 + DLC](https://github.com/bjarnimaron/FNCReborn-TU2). There are no
game files here; you need your own copy of the game.

## What it does

- **Physics knockdowns.** Five ways to go down: drops and whips, legs give way, goes limp, falls stiff, or
  locks up standing. No two falls are quite the same.
- **Solid ropes.** A boxer can lean back over them, slide down them or drop back into the ring.
- **Longer replays.** They show the combination that led to the knockdown, in slow motion, from five new
  cameras.
- **Punch settings.** Extra punch power and one-punch knockdowns, both off by default.
- **A menu in the game.** Press F9. It works with a mouse, keyboard or controller.

## Make it your own

Everyone has their own idea of a good knockout, so the sliders are there to suit your taste. Pause the
fight, press **F9** and move them. Changes apply right away and are saved when you close the menu. Press
**F7** in a fight to drop your opponent and see the result.

| If you want | Change this |
|---|---|
| Harder landings | **Slam** up |
| Softer landings, no head whip | **Slam** down to 0 |
| Faster or slower falls | **Fall speed** (100% is real life) |
| More stiff, frozen knockouts | **Locks up standing** and **Falls stiff** up |
| Looser bodies | **Body stiffness** and **Leg strength** down, **Loose back** up |
| Heads snapping further round | **Head snap** up |
| Punches that send him flying | **Punch momentum** up |
| Falls that are more predictable | **Mixed reactions** down |
| Some of the game's own knockdowns | **Head shots** and **Body shots** down |

Every slider has a short explanation in the menu. To put one back to its default, select it and press
Backspace, or X / Square on a controller. All settings are described in
[docs/RAGDOLL.md](mod/docs/RAGDOLL.md) and [docs/REPLAY.md](mod/docs/REPLAY.md).

## Install

The short version; [INSTALL.txt](INSTALL.txt) has every step.

1. Get [FNC Reborn - TU2 + DLC](https://github.com/bjarnimaron/FNCReborn-TU2) and the things its README
   asks for.
2. Copy everything **inside** the `mod` folder into your FNC Reborn folder, next to `setup.bat`. Replace
   the files when asked.
3. Run `build_ragdoll.bat`, then start `dist\FNCReborn.exe`.

If you have built the game before, this takes a few minutes. A first build takes 30 to 90 minutes.

## Keys

| Key | What it does |
|---|---|
| F9 | Settings menu |
| F6 | Ragdoll knockdowns on / off |
| F7 | Test: drop the opponent (Shift+F7 drops your own boxer) |
| F8 | Write a report of the last knockdowns |
| Circle / B in a replay | Next camera |
| Cross / A in a replay | Skip |
| Either stick in a replay | Hold forward for faster, back for slower |

## Known issues

- A falling boxer passes through the other boxer.
- An arm or leg sometimes comes to rest in an odd position.
- The ropes may be slightly off: he sinks into them or stops short. Adjust **Rope distance**.
- Offline only.

Seen a strange fall? Open an issue and attach `dist\FNCReborn_ragdoll.txt`, which describes the last few
knockdowns. For a crash, attach `dist\FNCReborn.log` and `dist\FNCReborn_crash.txt`. Please never upload
`FNCReborn.exe` or the `dist` and `build` folders, because they contain the game.

## Inspiration

This mod was inspired by other knockout mods that have not been released and by videos of them, above all
[this one](https://www.youtube.com/watch?v=2zEwx_pgXhA). It uses none of their code or files; everything
here was written from scratch to get a similar feel.

## Source code

The `mod` folder is the full source code. There is no ready-made program to download, because a built game
contains the game's own code. [changes-to-existing-files.patch](changes-to-existing-files.patch) shows what
changed in the three files that belong to FNC Reborn.

## Credits and license

- [FNC Reborn](https://github.com/whompay/FNCReborn) by Whompay
- [FNC Reborn - TU2 + DLC](https://github.com/bjarnimaron/FNCReborn-TU2) by bjarnimaron
- ReXGlue SDK by Tom Clay and contributors

Apache License 2.0; see [LICENSE](LICENSE) and [NOTICE](NOTICE). Keep both if you share this.

This is a fan project. It is not affiliated with or endorsed by Electronic Arts. "Fight Night" and "Fight
Night Champion" are trademarks of their owner.
