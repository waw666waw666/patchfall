# PATCHFALL — Zero-Day Defense

OpenGame Game Jam #1 entry (Strategy genre; cross-submit to Chroma Awards Game / Puzzle & Strategy).
Deadline: 2026-12-19 15:59 Beijing (2026-12-18 23:59 PT). Prize pool $100,000; genre top-3 $2,500/$1,500/$1,000.

## Topic judging (2026-12-11)
Diverged: (1) security tower-defense with roguelite patch drafts, (2) prompt-injection social-deduction,
(3) rhythm firewall, (4) physics platformer, (5) deck-building SOC sim, (6) arena shooter.
Judged on creativity / depth / fun / performance / visual fidelity (equal weight), buildability in days,
and genre crowding (Puzzle & casual most crowded; Strategy mid). Winner: (1) — security is the author's
home turf, draft-after-every-wave gives depth and replay, single-file canvas guarantees performance,
and the same build cross-submits to Chroma.

## The game
20 waves + endless. 5 defenses (Firewall burn/slow, Scanner reveals stealth, Sandbox splash,
Honeypot taunt/economy, IDS Sniper crits), 6 enemy types (Worm, Bot, splitting Phish, Trojan,
stealth Rootkit, shielded Ransomware boss every 5 waves), tower upgrades/sell, 8 stacking draft
patches, speed/pause/mute, keyboard shortcuts, procedural WebAudio SFX, local best score.
No account, no payments, no ads, no external assets or APIs — first frame renders offline.

## Run
Open `index.html` in a desktop browser. Static single file, index.html at root.

## Submission copy
Title: PATCHFALL — Zero-Day Defense
Tagline: Draft a patch after every wave. Hold the Core for 20 waves.
Description: Exploits ride the glowing path to your Core. Build five kinds of defense — burning
Firewalls, stealth-revealing Scanners, splashing Sandboxes, credit-minting Honeypots and
crit-sniping IDS — then draft one permanent patch after every wave and stack a build that can
kill shielded Ransomware bosses. 20 waves, endless mode, no installs, no account.

## Check rounds
- R1 (2026-12-11): JS syntax check pass; headless Chromium screenshot of intro + live wave
  (towers placed, credits deducted, range ring renders). Hover ghost + decor added after R1.
- R2 (judge view): pending — balance pass waves 1/5/10/20, first-minute fun check.
- R3 (overall): pending — resize, pause/speed, game-over/victory/endless paths, file size.
- R3 static partial (2026-12-11 02:44 watchdog): single script node --check pass, 22,509 bytes, no external http refs; endGame win/lose + endless continue + localStorage best present in code. Balance/first-minute (R2) and live resize/pause paths still pending; not submitted.
Do not submit before R2/R3 and before registration/account state is confirmed in browser.
- R2 balance (2026-12-11 03:14 watchdog): wave raw-HP vs cumulative credits computed — w1 238HP/343cr, w5 6,797/1,341, w10 29,792/3,881, w20 253,057/12,489 at 1.16^(n-1) scaling; best tower ~32.5 DPS/100cr makes w20 effectively unwinnable. Enemy HP scaling tuned 1.16→1.10 per wave (spawn + phish-split bots, 2 sites), w20 raw HP ≈92k. node --check pass, 22,509 bytes. Live playtest of w5/10/20 and first-minute fun still pending; not submitted (registration also not through).
- R2 balance cont. (2026-12-11 04:14 watchdog): effective-HP audit incl. boss shield + phish splits — w5 eff 8,845 / w10 29,164 / w20 147,229 vs credits-before 903/3,199/11,839, boss waves still spiked after 1.10 tuning. Boss tuned hp 2600→1400, shield .45→.30 (w5 eff ≈4,851, w20 eff ≈80,509); fixed phish-split bot maxhp not scaled (health bar wrong). node --check pass, 22,533 bytes. Live playtest w5/10/20 + first-minute still pending; not submitted (registration not through).
- R2/R3 live playtest (2026-12-11 04:44 watchdog): headless Chromium real clicks — intro→place 2 Firewalls (credits 260→140, too-close toast works)→wave 1 cleared in ~25s at 1x, core 20/20 intact, credits 223, score 625, draft overlay with 3 patches shown; pause/resume label, viewport resize 1280x800→1000x700 mid-wave, zero page/console errors. First-minute loop works. Still pending: w5/10/20 live balance, victory/endless paths, registration (Turnstile blocked), not submitted.
- R2/R3 final balance (2026-12-11 05:14 watchdog, recorded 05:44): full bot playtest (headless Chromium, legal placement verified min 69px from path / 69px tower spacing) cleared all 20 waves at 1.10 scaling with Core 20/20; 1.14 and 1.18 also cleared flawless, final enemy HP scaling set 1.14/wave (spawn + Phish splits in sync), re-run 20 waves + endless wave 21 cleared, Core 20, score 246,645, zero page errors, node --check pass. R2/R3 done; only blocker is OpenGame registration (Turnstile), not submitted.
