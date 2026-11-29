# astronaught

A video signal put through a Space Echo — a model of the Roland RE-201, as an
FFGL effect for Resolume Arena/Avenue. C++/GLSL, CMake MODULE → universal
`.bundle` (macOS) + Windows `.dll`. Public MIT repo.

Read `AGENTS.md` before changing the tape, the heads or the loop.

## Commands (CMake)
- Configure: `cmake -B build -DCMAKE_BUILD_TYPE=Release`
- Fast dev build: add `-DCMAKE_OSX_ARCHITECTURES=arm64`
- Build: `cmake --build build`
- Install to Resolume: `cmake --install build`
- Render a frame offline: `./build/astest --out /tmp/f.png --frames 150`
- A factory preset: `./build/astest --out /tmp/f.png --preset 2`
- Measure a setting without judging it: `./build/astest --stats --set "Intensity=0.8"`
- List parameters, with types and any at the 16-character limit: `./build/astest --list`
- Set anything by its host-facing name: `--set "Repeat Rate=0.35" --set "Mode=10"`

## Verify
- **Everything (30 checks, clean universal build): `tools/verify.sh`** (the
  Arena preset XML check is skipped without the stoatworks-backend checkout)
- The whole machine: `./build/astest --all`
- The Mode Selector against Roland's table: `./build/astest --modes`
- The heads are at 1 : 2 : 3: `./build/astest --ratios`
- Repeat Rate's range, and which way it runs: `./build/astest --delay`
- The transport is frame-rate independent: `./build/astest --rate`
- **Changing Repeat Rate drags the echoes: `./build/astest --drag`**
- The three heads wobble independently: `./build/astest --chorus`
- The GLSL tape read against `Tape.cpp`: `./build/astest --read`
- Mix at zero is transparent: `./build/astest --identity`
- Premultiplied in and out, clear stays clear: `./build/astest --alpha` (five
  checks, all failing on the 0.1.3 shaders)
- Drawn as Resolume draws it: `--repeat N` on any render draws every frame N
  times at the same host time. verify.sh renders the defaults, Tape Ambience
  (8), Spring Only (10) and Long Throw (3, 240 frames, stride 2) with and
  without `--repeat 3` and compares the PNGs to the byte.
- Every preset renders structure: `./build/astest --presets`
- A hostile machine leaves no NaN: `./build/astest --guard`
- No dead controls: `python3 tools/sweep.py`
- The demo's shaders are the plugin's: `python3 demo/tools/check_shaders.py`
- The demo's port against the plugin class: `demo/tools/crosscheck/crosscheck.sh`
- Resolume's preset menu is current: `python3 tools/arena_presets_table.py --check`,
  then the kit's `build . --check` (verify.sh runs both)

## Presets in Resolume's own menu
From 0.1.4 the plugin writes twelve presets into
`Documents/Resolume Arena/Presets/Video Effects/SW Astronaught/` on first load in
Arena or Avenue: the ten rows of `source/Presets.h`, plus Echoes Only and All
Heads Wash from `presets/arena-extra.json`.
- Change a row in `Presets.h` or an extra, then:
  1. `python3 tools/arena_presets_table.py` regenerates `presets/arena.json`
     from `source/Presets.h` plus `presets/arena-extra.json`.
  2. `python3 ~/Projects/infrastructure/stoatworks-backend/resolume-presets/arena_presets.py build .`
     writes `presets/arena/**.xml`, which CMake compiles in
     (`arena_presets_embed(astronaught_core … AN01)` in `CMakeLists.txt`).
  3. `tools/verify.sh` checks both are current.
- `source/ArenaPresets.{h,cpp}` and `cmake/ArenaPresets.cmake` are vendored from
  the kit: fix the master and re-run `resolume-presets/sync.sh`, never the copy.
  `installBundled` is called in the constructor; it never deletes, never
  overwrites a file it didn't write, and keeps its ledger in Application
  Support / %APPDATA%. `STOATWORKS_ARENA_PRESETS=off` stops it.
- `keep` is Mix and Arena's Opacity, so a preset sets the whole machine.
- **Mode is written by option name, double spaces and all** (`"4  Heads 2+3"`,
  `"11 All + Rev"`): that is how Arena lists it. An extra with one space is not
  an option.
- The crosscheck builds the class from a hand-kept source list without CMake,
  so it links `demo/tools/crosscheck/arena_presets_stub.cpp` for
  `installBundled`.
- In Arena 7.29 on macOS every one is listed and recalls exactly what arena.json
  asks for (`arena_presets.py check`). On Windows: in Arena 7.27.1 in a virtual machine with no graphics card, the CI build loads with all 28 controls as they should be, draws, and lists all twelve presets, each recalling exactly.

## Notes
- ☠️ **Resolume draws each instant several times** (preview, output,
  thumbnails) with the same SetTime. A step under `kRepeatSeconds` (0.5 ms) is a
  repeat, at most `kMaxRepeats` (8) in a row; past that the clock is stuck and
  every call is a frame again. A repeat winds nothing, records nothing, leaves
  the tank alone and keeps `span` and `lastHostTime`; only the output stage
  draws. At dt = 0 the tank pass writes black (`acc * 0 + src * 0`), and a
  stride that counts draws lays the same instant on the tape twice.
- ☠️ **Everything is PREMULTIPLIED, in and out.** Never multiply colour by its
  own alpha again. The tank carries its own alpha (not `vec4( tank, 1 )`, which
  put Reverb Volume into every pixel's alpha: a black veil on keyed clips).
  Hiss is weighted by what is being recorded, or it lands on clear areas. The
  gap loss filters alpha with the colour; the knee and the shelves don't touch
  alpha.
- ☠️ **verify.sh feeds grep here-strings, not `printf | grep -q`.** Once the
  embedded preset XML took `strings` past the 64 KB pipe buffer (147 KB), the
  printf died of SIGPIPE and both string checks failed with the strings present.
- ☠️ **The tape is indexed by POSITION, never by time.** Every recognisable
  Space Echo behaviour — the drag, the chorus, the tear — is a consequence of
  that one decision. A version that stores a frame with a timestamp and
  subtracts a delay renders something plausible, passes a smoke test, and has
  silently deleted all three. `--drag` and `--chorus` are what notice.
- **The three delays are ONE number.** The heads are bolted at equal intervals,
  so 1 : 2 : 3 is geometry. `Head Spread` is declared an extension for exactly
  that reason.
- **The Mode Selector's table is transcribed, not derived.** There is no
  echo-only 1+2, 1+3 or 1+2+3 position. `--modes` holds a second transcription.
- ☠️ **The head bus IS normalised, and that is not escapement's averaging bug.**
  A video signal is unipolar, so three heads over a static area sum to 3× with
  nothing to cancel them. The loop gain is set separately by Intensity, on the
  already-normalised bus. `Shaders.h` states the distinction; read it before
  reaching for the "fix".
- ☠️ **The record amplifier's knee must have gain ≤ 1 everywhere.** The
  normalised soft clip `tanh(x*k)/tanh(k)` has a small-signal gain of `k/tanh(k)`
  — 2.8 at Saturation 0.35 — which is an amplifier inside a feedback loop. It is
  a limiter now: transparent below the knee, compressing above.
- **The tank is fed from the INPUT, in parallel with the tape.** Feeding it from
  the head bus puts every repeat through the springs again.
- **Playback runs BEFORE record.** That is the feedback loop. Reversing them
  closes it within one frame and the delay stops being a delay.
- **A parameter change must NOT erase the tape** — the opposite of the fleet's
  GPU habit. Only a resolution change may, and `Store::ConsumeResized` is the
  only thing that does.
- **Everything filters along the scan and only along the scan.** Tape has one
  frequency axis. A symmetrical blur makes this a lens effect.
- **Sweeping needs a fresh instance per render and ~90 frames.** The tape is
  state, and two frames is a quarter of the shortest delay — every Echo control
  reads dead.
- ☠️ **`set -o pipefail` plus `grep -q` reports a failure when the string IS
  present**: grep exits early, the producer dies of SIGPIPE. `verify.sh`
  captures into variables first.
- FFGL truncates every parameter name at 16 characters. `astest --names`.
- `SetParamInfo` clamps a STANDARD default into 0..1 before `SetParamRange` can
  widen it, so every numeric parameter is 0..1 and mapped in `Controls.cpp`.
- Override `SetTextParameter` to return FF_SUCCESS for the About block, or no
  host can instantiate the plugin at all.
- `astronaught_core` is an OBJECT library, not STATIC — the plugin registers
  itself from a file-scope constructor nothing references by name.
- macOS build must be universal. Verify with `lipo`, never the build log.
- `sample`, `input`, `output`, `filter`, `common`, `active`, `layout` are GLSL
  reserved words. Shader errors surface only at runtime, in the diag log.
- Public repo. "Commit" = commit **and** push.

## Browser demo
- `demo/` is the page at https://astronaught-demo.stoatworks-labs.com (Cloudflare Worker
  `astronaught-demo`, a ROUTE on a proxied AAAA 100:: record -- the zone's custom domains
  are full; deleting the record takes the page dark with a green deploy). `deploy.yml`
  redeploys it on a push to main; by hand: `cf-run npx wrangler deploy`.
- `demo/shaders.js` is GENERATED: after changing `source/shaders/*.cpp` run
  `python3 demo/tools/check_shaders.py --write`; verify.sh fails on drift, on a new
  `...Fragment()` the check does not list, and on a change to how the pieces are joined.
- `demo/port.js` is the CPU half by hand (Controls, Heads, Transport, Tape, Spring,
  Presets, Store's sizing, ProcessOpenGL's bookkeeping, SetFloatParameter). Change it
  with the C++: `demo/tools/crosscheck/crosscheck.sh` (verify.sh runs it; needs node, the
  submodule and a GL context, ~40 s) drives the real class and the port through 3,280
  frames, repeated instants and a stopped clock included, and fails on any integer,
  parameter or uniform that differs. A new uniform is a
  new key in the pass's object in `AstronaughtFrames.frame()`.
- The C++ is built twice there: `-ffp-contract=off` (bit-identical bar libm's last bits)
  and native (arm64 fuses multiply-adds JavaScript can't). Floats get 1e-5 relative.
- `demo/vendor/` is the shared kit: never edit it, re-vendor from the backend's
  `resolume-demo/kit` on origin/main.
- The tape is the plugin's: 96 RGBA8 layers at Store.cpp's 384 MB budget. A browser that
  refuses it gets half, then half again, and the line under the picture says so.

## Not done yet

- **No NVIDIA or AMD driver has run it.** An earlier build was verified on
  Apple's GLSL compiler and on Mesa llvmpipe (win-lab, no GPU) — two compilers,
  no discrete-GPU driver. v0.1.4 has been loaded in Arena 7.29 on macOS and its
  presets checked there; v0.1.4 on Windows: in Arena 7.27.1 in a virtual machine with no graphics card, the CI build loads with all 28 controls as they should be, draws, and lists all twelve presets, each recalling exactly.
- **Never used on a show.** The macOS artefacts are Developer ID-signed and
  notarised, and have been since v0.1.0.
- **No plugin-bench expectation.**
- **No OpenFX target, and not "not yet".** A tape loop cannot answer an OFX
  host's request for an arbitrary frame in arbitrary order. Reasoning is in
  `CMakeLists.txt`.
- **No trace overlay.** ferric has `Show Trace`; a plot of where the three heads
  are sitting on the tape would be the most useful diagnostic this plugin could
  have, and would have made three of the four early bugs visible at a glance.

## Diagnostics

`source/Diag.{h,cpp}` — log file only, no crash handler (this runs inside
Resolume), no bundle command.

    ~/Library/Logs/astronaught/astronaught.YYYY-MM-DD.log
