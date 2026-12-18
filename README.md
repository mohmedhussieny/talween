# talween — fixed build

The live site (https://talween.web.zaka.live/) was built by a tool whose source
project is gone; only the built bundle exists. This repo takes that deployed
bundle as the source of truth and applies two fixes to it, so the published
page is the same app, not a rewrite.

Fixes
1. Default "amount of detail" 55 -> 85. At 55 the face came out as broken
   dashes; 85 keeps the features continuous. The slider is untouched (0-100).
2. Face-aware crop before conversion. A 200-line MIT face detector (pico.js,
   vendored in `vendor/`) finds the largest face and the image is cropped to
   it (face ~1/3 of the frame, lifted slightly to keep the hair) before the
   line conversion runs. No face found, or the detector fails -> the original
   whole-frame conversion runs unchanged.

Privacy: everything still runs in the browser. The detector's cascade ships
inside the page (base64), so the page makes no network request at all after
load and the photo never leaves the device.

Build
    python3 build_single.py     # -> single/index.html (one self-contained file)

`src/` holds the deployed bundle exactly as served, plus index.html, the CSS
and the favicon. `build_single.py` inlines the CSS, the bundle and the face
cascade into one file so it can be hosted anywhere without a build step.
