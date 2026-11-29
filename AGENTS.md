# Working in astronaught

A model of the Roland RE-201 Space Echo, as an FFGL effect for Resolume. This
file is the *why*; `CLAUDE.md` is the short command reference. Read this before
changing the tape, the heads or the loop.

---

## The one idea

**The tape is indexed by position, never by time.**

Everything else here is bookkeeping around that. A frame is laid on the tape
wherever the tape had reached when it was recorded; a playback head is a fixed
distance down the path; the delay is the time the tape takes to cover that
distance, and is stored nowhere.

Three behaviours follow with no code of their own, and all three disappear
silently if anyone replaces the position integral with a timestamp and a
subtraction:

| behaviour | why it falls out | the check |
|---|---|---|
| Changing Repeat Rate **drags** the echoes already recorded | the material does not move; only the rate at which heads reach it does | `--drag` |
| The three echoes wobble **independently** | each head reads a different point, so each sees the speed error from a different moment | `--chorus` |
| The picture comes back **torn and stretched** | a frame occupies a *span* of tape, and a head almost never lands on a boundary | `--read`, and looking at a frame |

A timestamped version renders something plausible. It passes a smoke test. It is
not a tape echo. If you are about to make the tape simpler, read
`Transport.h` first, and run `--drag`.

## Load-bearing invariants

- **The three delays are ONE number.** The heads are bolted at equal intervals,
  so 1 : 2 : 3 is geometry rather than tuning. `Head Spread` is declared an
  extension in the README precisely because it breaks something the hardware
  could only break with a screwdriver.
- **The Mode Selector is transcribed, not derived.** `astest --modes` holds a
  second, independent transcription so that editing it takes two deliberate
  changes in two files. Its negative assertions matter as much as its positive
  ones: there is no echo-only 1+2, 1+3 or 1+2+3.
- **Playback runs before Record.** That ordering *is* the feedback loop.
- **The tank is fed from the input, in parallel with the tape.** Roland is
  explicit about this and it is one line to get wrong.
- **A parameter change must not erase the tape.** The opposite of the fleet's
  usual GPU habit — the tape is the instrument's memory, and clearing it on a
  slider move makes every control a reset button. Only `Store::ConsumeResized`
  may erase, and only on a resolution change.
- **Everything filters along the scan and only along the scan.** Tape has one
  frequency axis. ferric argues this at more length and is right.

## Where a picture is unipolar and a Space Echo's signal is not

This is the only place the model deliberately departs from the circuit, it does
so in three places, and all three have the same cause. Audio repeats are as often
negative as positive and partly cancel. A picture has no negative half, so
anything that sums accumulates, every time, with nothing to cancel it.

Modelled literally, the plugin had **four usable selector positions out of
twelve** and `--presets` failed six of ten.

1. **The head bus is normalised** by the number of heads up. `Shaders.h` states
   at length why this is not escapement's averaging bug — the short version is
   that escapement's `/= tapCount` was *inside a feedback loop*, where 1/N is a
   loop gain, and this one is on the bus leaving the machine while the loop gain
   is set separately and explicitly by Intensity.
2. **The record amplifier's headroom is shared** between input and regeneration.
3. **The tank is a normalised one-pole**, so a driven tank settles at the input
   level rather than at ten times it.

Any future change that "restores fidelity" by removing one of these should run
`--presets` first and look at what it renders.

## Traps that have already bitten, here

- ☠️ **A soft clip is not a limiter.** `tanh(x*k)/tanh(k)` maps 1 to 1, which
  looks like the property you want, and has a small-signal gain of `k/tanh(k)` —
  2.8 at Saturation 0.35. Inside a feedback loop that is an amplifier, and the
  loop was white in three transits at any Intensity. The knee is transparent
  below itself now and compresses above, which means heavy Saturation folds the
  peaks down. That trade is the right way round; the other way is unstable.
- ☠️ **A blur that compounds accumulates in QUADRATURE.** `Dispersion` was sized
  by eye at "a small blur per frame" and was 0.0003 of picture height — a third
  of a pixel, and after a two-second tail still under half a pixel at 1080. It
  was completely dead and **only `tools/sweep.py` noticed**, because a dead
  control renders a perfectly good picture. Size a compounding effect from
  `sqrt(n) * r`, not from `r`.
- ☠️ **`set -o pipefail` plus `grep -q` fails when the match is EARLY.** grep
  exits on the first hit, the producer dies of SIGPIPE, and the pipeline's status
  is that signal. `strings | grep -q` reported two strings missing that were
  plainly in the binary, while `nm | grep -q` on the line above passed — because
  nm's output fits the pipe buffer. That difference is what made it look like a
  linker problem. `verify.sh` captures into variables first.
- **The harness must upload the test card flipped.** `glTexImage2D` treats the
  first row of data as t = 0, which is the *bottom*. Uploading a top-down card
  unflipped hands the plugin an upside-down frame, `scan` runs backwards, and the
  tear rolls the opposite way from the way it will in Resolume — so every
  judgement made by looking at a rendered frame is about a picture no host will
  produce. `--identity` caught it.
- **A stride longer than the ring is never the right answer.** On the first
  frame no time has passed, `perFrame` is degenerate, and `strideFor` returned
  31,910,486 — after which the record head never passes again and the tape runs
  on with nothing written to it. Clamped at `kSlots`, and the stride follows a
  smoothed span so one stalled frame cannot step the recording density.
- **The playback head sweeps from the START of the frame.** `position` has
  already been advanced by the time the pass runs, and handing that over puts
  every head one frame of tape further on than it is.
- ☠️ **Resolume draws the same instant several times, and a repeat is not a
  frame.** It draws each instant for its preview, its output and its
  thumbnails, with the same SetTime each time (measured in Arena 7.29). Up to
  0.1.3 every one of those draws ran the whole machine at dt = 0. At dt = 0 the
  spring's coefficients are all zero, so the tank pass wrote `acc * 0 + src * 0`
  and the tank was emptied on every frame: Reverb Time did nothing, and Spring
  Only at Direct Volume 0 was black. The record head counted DRAWS, so each
  repeat laid a second slot of the same instant on the tape, and the span floor
  dragged the smoothed span, and with it the recording density, down. Now a
  step under `kRepeatSeconds` (0.5 ms) is a repeat: it winds nothing, records
  nothing, leaves the tank alone, and keeps `span` and `lastHostTime`, so a run
  of repeats can't creep forward into looking like a frame. The head bus and
  the tank still hold the instant's first draw, and only the output stage draws
  from them. More than `kMaxRepeats` (8) in a row is a stopped clock, and every
  call counts as a frame again. verify.sh draws four runs once and three times
  and compares to the byte; all four differed before.
- ☠️ **Everything is premultiplied, in and out.** An FFGL host hands an effect
  premultiplied colour and reads its output the same way. Three habits from the
  straight-alpha world were each wrong here, and opaque test cards hid all three:
  `direct.rgb * direct.a` and the same on the tank's input squared the alpha of
  every soft edge (a half-transparent source rang at a quarter of its light);
  adding `vec4( tank, 1 ) * ReverbVolume` put Reverb Volume into the alpha of
  every pixel, a black veil over a keyed clip; and unweighted hiss went onto the
  tape with no alpha under it, which the host ADDS to the layer below. The tank
  now carries its own alpha, hiss is weighted by what is being recorded, and
  the gap loss filters alpha with the colour (a low-pass of unity gain moves
  coverage without scaling it). The knee and the Bass/Treble shelves stay off
  the alpha: those are levels, not coverage. `astest --alpha` has five checks,
  and all five failed on the old shaders.
- ☠️ **`printf | grep -q` is the same pipe again.** verify.sh captures `nm` and
  `strings` into variables (the pipefail trap above) and then feeds grep a
  here-string. Once the embedded Arena preset XML took `strings` past the 64 KB
  pipe buffer (147 KB over both slices), bash's printf died of SIGPIPE on every
  run and both string checks failed with their strings present.

## Fleet traps that apply here

These are documented in
[fleet-notes](https://github.com/stoatworks-labs/fleet-notes) and are repeated
only where this repo depends on them.

- **FFGL truncates parameter names at 16 characters** and the SDK does not
  enforce it, so every offline harness passes and only the host is wrong. Six
  fleet plugins shipped `Background Opaci`. `astest --names` is the gate, and it
  reports names that are *exactly* 16 rather than passing them silently — the
  host cannot tell "fits exactly" from "truncated" and neither can the test.
- **A factory preset is an OVERRIDE, not a write.** Resolume does not consume
  value events; it goes on pushing the values it still believes in, so a naive
  "a covered control changed, so drop to Custom" rule fires on the host's own
  echo. `Presets.h` has the full story. `seedHostSent()` must run *before* any
  preset can be applied.
- **Resolume matches a saved composition's parameters BY NAME.** Reordering ids
  is safe; renaming a released control silently loses everybody's saved value,
  and since only non-default values are written there is nothing left in the file
  to notice it by. Option *elements* are stored as numbers — append, never
  insert.
- **`SetParamInfo` clamps a STANDARD default into 0..1** before `SetParamRange`
  can widen it, so every numeric control is 0..1 and mapped in `Controls.cpp`.
- **A TEXT parameter with no `SetTextParameter` override makes the whole plugin
  un-instantiable** in any real host, while every class-level harness passes.
- **`astronaught_core` is an OBJECT library.** In a STATIC archive the linker
  may drop the translation unit whose file-scope constructor registers the
  plugin, giving a bundle that loads, exports `plugMain`, and reports that it
  contains no plugins.
- **Verify universality with `lipo`, never the build log.**

## Verified vs assumed

**Verified**, by `tools/verify.sh` against a clean universal build:

- the mode table, the head ratios and the delay range, against Roland's figures
- the drag and the chorus, as measurements rather than assertions
- the GLSL tape read against `Tape.cpp`, to 1.6e-6 on every row
- transparency at Mix 0, byte for byte
- premultiplied in and out: clear stays clear, a key's clear area stays clear
  under the tank, the direct path passes a half-transparent source to the byte,
  and the tank rings at the source's own fraction of light and coverage
- a run drawn three times an instant is the same picture as one drawn once, on
  four runs including the tank alone and a slow tape that skips frames
- all ten presets render structure; four hostile machines leave no NaN
- all 22 controls reach the picture
- the bundle is universal, exports `plugMain`, and its plist names the binary
  that is on disk
- Resolume's preset menu matches `Presets.h`, and the compiled-in XML matches
  that (when the stoatworks-backend checkout is there)

**Verified in Arena 7.29 on macOS, for v0.1.4:** loaded, and every preset in
Resolume's own menu is listed and recalls exactly the values
`presets/arena.json` asks for (`arena_presets.py check`). That check sets
values and reads them back; it never looks at the picture, so the repeat and
alpha fixes are proved in `astest`, not in Arena. v0.1.4 on Windows:
in Arena 7.27.1 in a virtual machine with no graphics card, the CI build loads with all 28 controls as they should be, draws, and lists all twelve presets, each recalling exactly.

**Verified in Resolume Arena 7.27.1 rev 15990**, with an earlier build, on macOS
(Apple M4 Max, GL 4.1 Metal) and on Windows (win-lab, Mesa llvmpipe 26.2.0,
GL 4.5, no GPU):

- registers as `Astronaught` uid `AN01` category 1 on both
- all four shader programs compile under **two different GLSL compilers**
- 27 parameters, none truncated, all 12 Mode elements complete
- the host clock is milliseconds, and the detection says so on both
- a factory preset applies, holds through 10 s of live rendering, and drops to
  Custom only on a genuine operator edit
- renders correctly on real footage on both
- Arena survives; 0 crash dumps on Windows

**Assumed, and not small:**

- **No NVIDIA or AMD driver has ever run it.** Apple's compiler and Mesa's are
  two data points and neither is a discrete GPU driver.
- **Nothing has been used on a show.**
- **No performance figure on any GPU but one.** 0.93 ms at 1080p on an M4 Max;
  llvmpipe is a CPU rasteriser and its numbers mean nothing here.
- Windows was tested with a `workflow_dispatch` build whose version string reads
  `0.0.0`, not with a tagged release artefact.

The 4K figure deserves one caution: the store is capped at 1365×768 by its byte
budget, so 4K is cheap *because the echoes are at a quarter of the composition's
linear resolution*. That is defensible — see Store.h — but it is not the same
statement as "it is fast at 4K".

## Resolume's own preset menu, from 0.1.4

The plugin carries twelve Arena-native presets and writes them into
`Documents/Resolume Arena/Presets/Video Effects/SW Astronaught/` (Avenue's own
folder in Avenue) on first load: the ten rows of `source/Presets.h`, plus Echoes
Only (heads 2+3, direct off) and All Heads Wash (every head into a long, dense
reverb) from `presets/arena-extra.json`.

```
source/Presets.h  +  presets/arena-extra.json
        │  tools/arena_presets_table.py
        ▼
presets/arena.json
        │  arena_presets.py build .   (stoatworks-backend/resolume-presets)
        ▼
presets/arena/Video Effects/SW Astronaught/*.xml
        │  arena_presets_embed(astronaught_core … AN01)   CMakeLists.txt
        ▼
compiled in; installBundled( &astronaught::diag::info ) in the constructor
```

`tools/verify.sh` checks both arrows are current. The kit lives outside this
repo, so a machine without the stoatworks-backend checkout skips the XML half.
`source/ArenaPresets.{h,cpp}` and `cmake/ArenaPresets.cmake` are vendored: fix
the master and re-run `resolume-presets/sync.sh`.

The installer runs once per process and only in Arena or Avenue. It keeps a
ledger (key AN01) in Application Support / %APPDATA%, never deletes, and never
overwrites a file it didn't write or one the user has edited since.
`STOATWORKS_ARENA_PRESETS=off` stops it writing anything.

Traps:

- **`keep` is what a preset must not reset.** The kit writes every control it
  isn't told to keep at its default. Here that is Mix and Arena's own Opacity,
  which Arena adds to every effect, so a preset sets the whole machine.
- **Choices are written by option NAME**, looked up in
  `presets/arena-schema.json`'s `values` (harvested from Arena), never as a
  position. Mode's names carry a double space after a single-digit position,
  `"4  Heads 2+3"`, and Arena lists them exactly so. An extra typed with one
  space names no option.
- **The extras don't set Preset**, so it is written at its default, Custom.
- **The crosscheck has no CMake**, hence `demo/tools/crosscheck/arena_presets_stub.cpp`.
  A new source file the constructor reaches needs the same treatment there.
- **The embedded XML makes the binary's strings big**: past the pipe buffer,
  which is the here-string trap above.
- **The installer never removes a preset you drop.** Remove a row and its file
  stays on every machine that already has it.

What the host has checked: in Arena 7.29 on macOS every one of the twelve is
listed in the preset menu and recalls exactly the values `presets/arena.json`
asks for (`arena_presets.py check`). That check sets values and reads them
back over REST; it never looks at the picture. On Windows: in Arena 7.27.1 in a virtual machine with no graphics card, the CI build loads with all 28 controls as they should be, draws, and lists all twelve presets, each recalling exactly.

## The browser demo (2026-10-28)

`demo/` is <https://astronaught-demo.stoatworks-labs.com>, built to the fleet's
`resolume-demo` kit rules (`~/Projects/resolume/specs/DEMO-BRIEF.md`) in the demo sweep
of 2026-10-28, on slipstream's shape. What a reader of it must know:

- **The shaders are the plugin's**: kVertex, kTapeFunctions, kMediumFunctions, kPreamble
  and the raw string each of Passes.cpp's four `...Fragment()` functions appends, spliced
  by `demo/tools/check_shaders.py --write` into `demo/shaders.js` and compared character
  for character. It also fails on a `...Fragment()` it does not list (ReadProbeFragment is
  listed as not carried: it is astest's probe) and on a change to the JOIN on either side.
  **All four programs compile and link in WebGL2 as spliced** (SwiftShader, headless
  Chrome). The playback pass's two 96-float uniform arrays fit WebGL2's guaranteed 224
  fragment vectors; SwiftShader offers 4,096.
- **The tape is the plugin's tape**, not a frame queue: one `TEXTURE_2D_ARRAY` of 96
  RGBA8 layers, written a layer at a time through `framebufferTextureLayer`, read per
  fragment by the plugin's own `tapeRead` over a slot table the port keeps, sized by
  Store.cpp's own arithmetic and 384 MB budget (1365 × 768 at 1080p, as in Arena). If the
  browser refuses the allocation the page halves the budget until it is allowed and says
  so under the picture (tested by making texStorage3D refuse: 960 × 540 came down to
  683 × 384 on 96 MB, and the port's Store bookkeeping followed). A lost context is
  reported too. The head bus and the tank are RGBA16F, so the page needs
  `EXT_color_buffer_float` and stops and says so without it.
- **The CPU half is a port, in `demo/port.js`** (no DOM, no GL, so node can run it):
  Controls, Heads, Transport, Tape, Spring, Presets, Store's sizing, and ProcessOpenGL's
  and SetFloatParameter's bookkeeping, written to RETURN each pass's uniforms. Math.fround
  is applied wherever the C++ rounds to float -- the transport's hash takes the fractional
  part of numbers in the thousands, where float and double disagree in the third digit.
- **`demo/tools/crosscheck/` holds the port to the real class.** `uniforms.cpp` drives
  `Astronaught` itself in a CGL context through `scenario.mjs`'s 3,280 frames and reads
  every active uniform of its four programs back with glGetUniform after each frame, with
  the tape position, stride and slot table through the accessors astest already uses, and
  every GetFloatParameter. `frames.mjs` runs port.js through the same. The scenario: every
  Mode position; Repeat Rate swept with echoes on the tape; Head Spread both ways; the tank,
  medium and transport at extremes; a fresh instance whose first instruction is a preset
  (seedHostSent); presets through a host that restates everything every frame, one that
  restates controls but says Preset only when it changes, and one that consumes value
  events (the page's); 30, 60, 144 and 10 fps; a stalled frame and a clock jump back;
  320 × 180, 640 × 360 and 1920 × 1080; a fast tape run that rebases the slot table
  several times; and, from 0.1.4, instants drawn three times as Resolume draws them
  (with the springs in, then on a slow tape whose record head skips frames), then a
  stopped clock, one instant drawn twenty times. **Every integer and parameter
  identical; of 980,073 values, 99.515% bit-identical built `-ffp-contract=off` and
  77.557% native arm64, and the rest within the 1e-5 relative tolerance.** The
  crosscheck builds the class from a hand-kept source list without CMake, so it has
  none of the compiled-in presets: it links `arena_presets_stub.cpp`, an empty
  `installBundled`, because the constructor still calls it.
- **Mutants**, one token each in port.js, all twelve caught by the final scenario
  (2026-10-28): the scrape weight, the stride's two slots of headroom, the head at the end
  of the sweep instead of the start, the rebase threshold, a preset row, a Mode table cell,
  the tank's -60 dB, the preset's echo rule, its restatement rule, its 1e-3 tolerance, the
  drop's event, and hostSent not seeded. With only the host that restates Preset every
  frame, the echo rule, the restatement rule and the seed all went UNCAUGHT: that host
  re-applies the preset over anything that dropped it in the same frame, so a broken rule
  changes nothing it can see. Hence the other two hosts and the fresh-instance opening.
- **The GL half only a reader checks** (the binding, the layer attach, the ping-pong), so
  frames were compared with `astest --out` on its own test card (ported to JS
  byte-for-byte), at 640 × 360 on the f/60 clock, the page's renderer in headless Chrome
  on SwiftShader against the plugin on Apple's GL (M-series): Mix 0 identical to the byte;
  the defaults (150 frames), a 600-frame slow tape with the tank, and seven presets at 240
  frames all within two levels of 255 and all but 0.02% within one. Long Throw, Runaway and
  Sick Transport, the three with Dropouts up, also differ in whole dropout blocks (0.06%,
  0.65%, 0.39% of pixels), where `hash21` lands a block on the other side of `TapeDrop`.
- **Decided without asking:** the page's panel is a host that CONSUMES the plugin's value
  events (Resolume does not), so a preset moves the sliders and a drop to Custom moves the
  dropdown -- and it reads them back mid-push, or the stale Preset later in the same push
  would re-apply the preset over the edit. Paused, a redraw runs only the playback heads
  and the output stage (readout's rule: no recording on a frame that did not happen).
  The clock's unit vote is not ported; the page's clock is declared seconds, as astest's
  is. Clips: `spot` (default), `scene`, `grid`, `detail`, `ramp`, `bars`, `alpha`. The
  About block is not on the panel.
- **Verified headlessly** (`--remote-debugging-pipe`, SwiftShader, console and Log
  events collected): no console errors; Mode 4 → 11 and Repeat Rate 0.52 → 0.9 change the
  picture; Dub Siren moves the knobs and holds, an Intensity edit drops it to Custom and
  keeps the edit; paused, the tape position does not move while Echo Volume still redraws,
  and Step advances it one frame; Defaults; `?embed=1&size=1280x720` renders with no
  banner and the hidden statement; 390 px wide has no sideways scroll; 1920 × 1080
  allocates the 384 MB tape.
- **Live** needs the proxied AAAA 100:: record for `astronaught-demo` (the zone's custom
  domains are full; `wrangler.toml` has a ROUTE), and `deploy.yml` needs the repo's
  `CLOUDFLARE_API_TOKEN` secret and `CLOUDFLARE_ACCOUNT_ID` variable. The live page logs
  one console error that is not the page's: the zone's injected challenge script, blocked
  by `script-src 'self'`, as on every `*-demo` host.
- `stoatworks-backend/resolume-demo/sync.sh` does not list astronaught yet: add it, or the
  vendored kit here is one nothing checks.
