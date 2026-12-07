# REVIEW

## Creative calls

- Picked storyline A (Rent day, handled): a paper rent receipt slams in, the balance crashes to
  $12.40, lime floods the frame and the app rebuilds the same frame through three features.
- Built as three scenes (rent-day 5 s, features 12 s, end card 3 s) at 1080x1920, 30 fps, on a
  120 BPM bed: cuts land on 0.5 s beats.
- The app is fictional ("spare"): its UI is a believable student budgeting app, not a captured
  product. No real brand was available, so the mark and screens are invented on purpose.
- Three features shown: split rent with roommates, bills set aside, safe to spend.
- Not built: storyline B (the number that follows you) and C (roommate court); both are saved in
  STORYLINES.md.

## What was checked

- Machine-checked: `check --json --samples 30 --at-transitions` - runtime, layout, safe zones and
  WCAG contrast pass with 0 errors; lint has one advisory (4 timed elements in the root).
- Measured on the rendered file: 1080x1920 h264 + aac, 20.0 s, -15.8 LUFS integrated,
  -3.4 dBTP true peak, no clipping. The sound was measured, not heard.
- The frames were not checked by a human eye. The review sheets are in
  `.hyperframes/artifacts/snapshots/` for a look before publishing.

## Weakest shot

The seam at 5 s: the lime brand sting hard-cuts into the sage app world. With more time I would
carry the wordmark into the app header as one continuous object, or make the lime retreat into the
safe-to-spend ring.

## Warnings kept on purpose

- Receipt fine print and app micro-labels (dates, status chips) sit under the 28 px craft floor:
  they are prop texture, the totals and row names carry the meaning.
- Entrance frames at t=0 (receipt sliding up, coin dropping) cross the safe-area edge for a few
  frames; every held frame is inside it.
- The pending -> paid chip crossfade and the bills tucking into the set-aside bar overlap on
  purpose for ~0.1 s; they are the animation, not a collision.
