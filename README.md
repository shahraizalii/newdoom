# single-menu-fix-v56 — Doom Glass dome with the v53 settings + stronger dome

Blum dome v1 (the saved Doom Glass AR system) + the v53 settings.
All 3 dishes. Blum red #E00102 / black.

## What is in this build

- **The glass dome, exactly as in the Doom Glass version**: clear dome
  (radius 0.82) over the pizza, silver metal ring where the dome meets
  the base, red glow ring around the dome base, dark metal base, black
  BLUM logo plate on the front of the base, soft shadow, 1-second light
  flash when the pizza pops up. The dome and base do NOT spin — the
  pizza spins inside, so the logo stays readable.
- **Dome now visible in daylight (the fix you asked for)**: the dome
  was almost invisible because its opacity was 0.08 — in a dark room
  you could see a little of it, in daylight nothing. It is now 0.22,
  so the white cover actually shows in daylight and the pizza still
  stays clear through it. To change it yourself: in index.html find
  the dome sphere (search "DOME CAPSULE") and change `opacity: 0.22`
  in its material line — lighter: 0.15, stronger: 0.30.
- **Experience page** with the **real-time countdown**: the number is
  the real seconds left, from the phone's real data speed — big like
  45 or 60 on slow data, small like 2 or 3 on fast data. Ticks down
  once a second, jumps to the newest real estimate when a file
  finishes. Holds at 1 with "Almost there..." if the camera is still
  not ready. New **"← Back to menu"** button on the loading screen.
- **Detach works straight away**: it finishes the pop-up animation
  first, so the pizza can never vanish if Detach is tapped in the
  first 1.5 seconds. "Attach back" puts the pop-up animation back.
- **360° button** + auto-spin (the pizza spins inside the dome).
- **Clean top bar**, label below it, no Drag: Rotate button, tidy
  bottom hint. Add to cart + Photo in AR. Self-hosted libs/.

## Not in this build (by choice)

- **No Smoke button**: the smoke wisps rise higher than the dome and
  would go straight through the glass. No ingredients or glow either —
  they are wider than the dome and would poke through it. Those
  effects live in v54, the bare-pizza version.

## Dishes

Still the 3 Melt9 pizzas as PLACEHOLDERS, as in the Doom Glass
version — Blum's real dish names, prices, photos and 3D models have
not been given yet. Phone and WhatsApp are blank, so the WhatsApp
button hides until a Blum number is added.

## Upload

Upload the WHOLE folder to GitHub (a new repo, like v3), replacing
everything. Wait 2 minutes, then scan a dish in Incognito on slow
mobile data. The saved Doom Glass AR system is still the old dome v1
until you approve this one — this v56 is a test build.
