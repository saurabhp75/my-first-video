# SPEC — spare, 20 s vertical ad

GOAL:    A student who just got hit by rent day thinks "spare handles this" and taps Download.
OUTPUT:  HyperFrames, 1080 x 1920, 30 fps
TIME:    20 s x 30 = 600 frames. 120 BPM music: 15 frames a beat, 60 a bar. Cuts on 0.5 s.
LOOK:    Three worlds, one system.
         - rent world: ground #FF5A36 (coral), ink #17211A, paper #FFFDF7, no lime.
         - app world:  ground #EFF4E6 (pale sage), ink #17211A, card #FFFFFF, brand green #1D5B41, lime #D9F45C only on the safe-to-spend ring.
         - end card:   ground #D9F45C (lime), ink #17211A, CTA #1D5B41.
         Display: Outfit 800, tracking -4%; hero 132 px, captions 64 px, UI labels 18-24 px.
         Body/UI: Inter, 500-700. Type never below 26 px.
         Flat vector + product UI, warm white cards, radius 32 px, hard offset shadow
         0 12px 0 rgba(23,33,26,.10), no gradients, 0% grain, 0% vignette.
OBJECTS: a paper rent receipt with a torn edge, a lime coin with an "s", the spare app screens
         (rent split, bills set aside, safe to spend), the Download button.
MOTION:  enter expo.out 0.45-0.6 s; colour flood / camera power2.inOut 0.5 s; exit power2.in 0.25-0.3 s;
         springs damping 0.55 on the coin and CTA only; staggers 2 frames between lines, 3-5 between rows.
         One hero move a shot; titles die still.
SHOTS:   0-150   rent day: receipt rises, $850 counts, DUE TODAY stamps, balance crashes to $12.40,
                 lime floods, "spare / rent day, handled."
         150-510 features: split rent -> bills set aside -> safe to spend, then lime floods.
         510-600 end card: coin drops, wordmark, Download free.
BANNED:  dark void, glow/particles, gradients, glass cards, cream+serif+mono look, three cards in a row,
         a phone floating in an empty canvas, docked logo, every scene entering the same way,
         titles drifting after they land.
QA:      frames 0, 30, 75, 105, 150, 180, 240, 270, 330, 390, 450, 495, 510, 540, 585
