# Claude Video Effects

**51 one-line video effects for talking-head Reels, Shorts and TikToks, inside Claude Code.**

You record. Claude edits. Drop a clip into Claude Code, type `/effects` plus an effect name, and you get back a finished MP4. No editing app needed.

By **Sanyam** · [github.com/sanyamupadhyay](https://github.com/sanyamupadhyay)

---

## 1. Install

Paste this in your terminal:

```bash
git clone https://github.com/sanyamupadhyay/claude-video-effects ~/.claude/skills/effects
```

Windows (PowerShell): use `$HOME\.claude\skills\effects` as the folder.

Restart Claude Code and you're ready.

**Don't use the terminal?** Ask Claude Code: *"Install the skill from github.com/sanyamupadhyay/claude-video-effects into ~/.claude/skills/effects"*

## 2. Use

Drag your video into Claude Code and say what you want:

```
/effects orbit from 3 to 6 seconds
/effects spotlight when I say "kill the lights"
/effects comment-box at the end, typing CLAUDE
/effects lean-in on the word "free", then moody for the rest
```

You can chain effects in one message, for example *"locked-on from 6 to 10s, orbit from 10 to 13s, reject-stamp when I say no"*.

On the first run, Claude installs what it needs (Python + ffmpeg). This takes about 2 minutes. Claude checks a few frames before it renders, so nothing ends up covering your face. Your original audio stays as it was. The result is saved next to your clip as `yourvideo_effects.mp4`.

## 3. The effects

Every effect tracks your face. When an effect would cover your face, it goes behind your head instead.

### Behind you
| Effect | What it does |
|---|---|
| `orbit` | Your reels circle around your head |
| `noise` | A stack of reels piles up behind you |
| `lineup` | Numbered tiles fan out above your head |
| `backdrop-word` | One giant word lands on the wall behind you |
| `huge-strike` | Huge serif word behind you, then a red line cuts through it |
| `crayon-write` | A red crayon scribbles your word on the wall and underlines it |
| `led-sign` | Lights dim and an LED sign types itself out behind you |
| `shortcut-rain` | Keyboard keys fall behind you |
| `rabbit-hole` | The room stretches into a tunnel |
| `red-collage` | You go black and white, a red word sits behind, three lines slam in |
| `pastel-word` | Lavender room, a big word, and a profile card that gets followed |
| `check-pills` | Grid-paper wall with your reels pinned up, then blue pills get ticked |
| `profile-wall` | Your reel grid fills the wall as a counter climbs |
| `headline-wall` | Headlines stack up behind you, then a total pops out in front |
| `match-cut` | News pages swap on one word, locked behind your head |
| `carousel-spin` | Your reels spin around you like a 3D carousel |
| `phone-fan` | Your reels spread out like a hand of phones |
| `fan-build` | Reel covers are dealt into a fan one card at a time |

### Pop-ups and overlays
| Effect | What it does |
|---|---|
| `comment-box` | An Instagram comment types out and posts |
| `tap` | A Follow button flips to Following |
| `messages` | iMessage notifications stack in with a soft glow |
| `todo` | A checklist next to your head that ticks off as you talk |
| `checklist` | A task list under your chin, each step goes green |
| `apple-toggles` | iPhone switches flip on, one line at a time |
| `glass-widgets` | Frosted glass widgets float around your head |
| `liquid-glass-graph` | A glass card with a rising graph and a counting number |
| `tier-list` | A tier list drops in and Claude lands in S tier |
| `the-bill` | Your words print out like a receipt |
| `reject-stamp` | A big red stamp slams down |
| `countdown-flip` | A 3-2-1 flip clock above your head |
| `uninstall` | A glitchy uninstall bar tears across the frame |
| `scribble` | Marker doodles draw themselves around you |
| `pause-point` | Freeze frame with a hand-drawn arrow |
| `headline-box` | Punch-in with a clean two-line headline |
| `tape-label` | A strip of yellow tape with your line sticks to your chest |
| `select-resize` | A selection box grabs a number and a cursor drags it bigger |
| `wave-trim` | Your voice waveform gets trimmed on screen until only the words are left |

### Layouts
| Effect | What it does |
|---|---|
| `split-headline` | A headline card slides in and pushes you to the bottom half |
| `broll-split` | B-roll on top with a price-tag sticker, you underneath |
| `swipe` | Before and after slider |
| `reel-frame` | Your video shrinks into a reel card |
| `place-in-grid` | You shrink into the middle of your 3x3 grid as reels pop in with view counts |
| `cover-star` | You become a magazine cover |
| `timeline` | Dark red film look with an editing timeline and a moving playhead |

### Camera and looks
| Effect | What it does |
|---|---|
| `locked-on` | Brackets lock on your face and the camera follows you |
| `lean-in` | Quick punch-in on one word |
| `slow-push` | Slow cinematic push-in as the background blurs |
| `over-the-shoulder-zoom` | Pushes into one corner with a graph, then the other corner |
| `spotlight` | The room goes dark, you stay lit |
| `dot-reveal` | You build up out of glowing dots, then snap into focus |
| `moody` | Moody colour grade |

Extra looks: `glitter-spotlight`, `cover-star look=editorial`, `liquid-glass-graph look=bento`.

## Tips
- Use a vertical phone clip with your face in frame.
- Give timings the way you'd say them out loud ("when I say *watch*"). Claude works out the exact second.
- Want your own reels in `orbit`, `noise`, `phone-fan` or `profile-wall`? Hand Claude a folder of screenshots.
- Charts, counters and headlines should show your real numbers, so tell Claude what they are.
- Output is 1080p. Ask for 4K if you want it (it renders slower).
- These effects don't add sound or captions. Add them in your editor of choice.

## Something looks off?
Tell Claude what's wrong ("the word covers my face", "too fast") and it will fix it and render again.

## Credits
Face tracking: [OpenCV YuNet](https://github.com/opencv/opencv_zoo) (MIT). Person cut-out: [MediaPipe Selfie Segmenter](https://ai.google.dev/edge/mediapipe/solutions/vision/image_segmenter) (Apache 2.0). Fonts: Archivo Black, Instrument Serif, Space Mono, Inter, Anton, Montserrat (SIL OFL) and Permanent Marker (Apache 2.0). Their licences are in `fonts/`. Everything else is MIT, see `LICENSE`.

Based on [claude-video-effects](https://github.com/Vibha-Ramprakash/claude-video-effects) by Vibha Ramprakash (MIT).
