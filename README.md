# ORANGE ICE — Tangerine Curling Club

An original, fully offline curling game in one self-contained file: `game/index.html`.
Open it in a desktop browser to play — no build step, no network requests.

- 4-end match vs an AI skip (four difficulties, three AI personalities), hammer rotation,
  live provisional scoring, sweeping with an estimated stopping point, slow-motion replay,
  and three one-stone endgame challenges.
- Mouse to aim, hold to charge power, release to deliver; A/D or wheel for curl;
  hold Shift / S / mouse while sliding to sweep. M mute, R restart, C challenges, P replay.

Entry program: `node main.ts` copies `game/` and `screenshots/` to `/output`
(or `$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` using `vendor/makefun-game.ts`.
