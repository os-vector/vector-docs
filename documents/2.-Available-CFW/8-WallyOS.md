# WallyOS

WallyOS is a CFW created by [bornaradusin](https://github.com/bornaradusin), maintained at [bornaradusin/WallyOS](https://github.com/bornaradusin/WallyOS). It is based on [WireOS](https://github.com/os-vector/wire-os-victor) and includes work from Viccyware and 1.6-claude.

## What is WallyOS?

WallyOS turns Vector into a more playful companion with his own behaviours, moods, games, screen effects and sounds, while keeping full voice control through [wire-pod](https://github.com/kercre123/wire-pod).

Some of its features:

- "Hey Wally" wake word and amber-gold eyes by default.
- Voice games and tricks: come to my hand, high five, roll a dice, flip a coin, rock paper scissors, sing, magic 8-ball, laser chase and more.
- New behaviours with their own animations and sounds: peekaboo, asking to be picked up, sneezing, humming, snake on his face screen and more.
- Better hearing (commands said in one breath, soft wake words, listening while he drives) and better face detection in low light.
- Settings for eye size, screen brightness, his own speaking volume and 60 fps animations.
- Automatic updates from GitHub releases.

The full feature list and voice commands are on the [wiki](https://github.com/bornaradusin/WallyOS/wiki). Some voice commands and settings need the [WallyOS build of wire-pod](https://github.com/bornaradusin/wire-pod).

## Installation

### Easy method

Open the [WallyOS setup page](https://bornaradusin.github.io/WallyOS/setup/) in Chrome or Edge on a computer or Android phone. It pairs Vector, unlocks him if needed, installs WallyOS and connects him to wire-pod.

### Unlocked Prod / dev

In the BLE terminal in recovery, after connecting him to Wi-Fi:

```
ota-start http://wallyos-dl.pc5-results.workers.dev/wallyos/latest.ota
```

or via ssh from WireOS or another CFW:

```
update-os http://wallyos-dl.pc5-results.workers.dev/wallyos/latest.ota
```

OSKR bots are not supported yet.
