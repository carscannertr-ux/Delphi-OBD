# AGENTS.md

## Cursor Cloud specific instructions

### What this repo is
`Delphi-OBD` is an **Embarcadero Delphi (Object Pascal) library** for OBD-II
diagnostics. There is no server/web app. The product is the library
(`src/`), its examples (`examples/`), design/runtime packages (`Packages/`),
and the DUnitX test suite (`tests/`).

### Big caveat: the compiler/tests need Windows + Delphi
Building the packages, compiling the examples, and running the DUnitX suite
(`tests/Tests.dpr` → `Tests.exe`) require **Embarcadero Delphi 11/12 +
Skia4Delphi**, which is Windows-only and commercial. The CI `build-and-test`
job (`.github/workflows/ci.yml`) is deliberately gated `if: false` and targets
a self-hosted Windows Delphi runner. **None of that can run on this Linux
cloud VM.** Do not attempt to compile `.pas`/`.dpr`/`.dpk`/`.dproj` here (there
is no Delphi/`dcc32`/`msbuild`, and Free Pascal cannot resolve the VCL/FMX/Skia
dependencies).

### What DOES run on Linux (the dev loop here)
1. **Static-check ("lint") suite** — the CI `lint` job is pure `bash`/`grep`
   and needs no dependencies. Source of truth: the `lint:` job in
   `.github/workflows/ci.yml`. It checks: no mangled `function`/`procedure`
   signatures, exactly one `end.` per unit, no stray `Redraw;` (use
   `Invalidate`), no double-buffer leftovers, trailing newline on every
   `.pas`, no CRLF, and a grep-based duplicate-catalog-key heuristic.
   - Known noise: the **duplicate-key check flags pre-existing catalog
     content**. Files under `catalogs/` legitimately repeat a DTC `"code"` in
     the `dtc_extended_data` array (one row per `record`), so the naive
     `grep | sort | uniq -d` reports them. This is not something to "fix" as
     part of setup; authoritative structural validation lives in the
     Delphi-only `Tests.OEM.CatalogIntegrity` fixture.

2. **API documentation build (PasDoc)** — the CI `docs` job
   (`.github/workflows/docs.yml`) renders HTML from `src/**/*.pas`. `pasdoc`
   is installed on `PATH` by the update script.
   - **Gotcha 1 — one file stalls PasDoc:** `src/RadioCode/OBD.RadioCode.Ford.V.pas`
     is an ~8.6 MB generated lookup table. Feeding it to PasDoc pins the CPU
     for many minutes (effectively hangs). **Exclude it** when building docs
     locally. Example:
     ```bash
     find src -name '*.pas' | grep -v 'OBD.RadioCode.Ford.V.pas' > /tmp/srclist.txt
     mkdir -p build/pasdoc
     pasdoc --format html --output build/pasdoc --title "Delphi-OBD API" --source /tmp/srclist.txt
     ```
   - **Gotcha 2 — exit code 1 is not failure:** PasDoc returns non-zero when
     it emits doc-comment/parse *warnings* (a handful of units use syntax its
     tolerant parser skips). HTML is still generated. Treat "0 `Error[`, 0
     `Fatal`" + populated `build/pasdoc/*.html` as success.
   - **Gotcha 3 — pinned version is stale:** `docs.yml` pins PasDoc `0.16.0`,
     whose GitHub release asset now 404s. The update script installs the
     latest release (`1.0.4` at time of writing) instead.
   - `docs.yml` runs `pasdoc @pasdoc.cfg` from `docs/`, but **`docs/pasdoc.cfg`
     does not exist** in the tree; invoke `pasdoc` directly with `--source`
     as above.

### Preview the generated docs
Serve statically (they are plain HTML): `python3 -m http.server 8137 -d build/pasdoc`.

### Do not kill processes by name
PasDoc can spawn long-running; stop it by its specific PID, never with
`pkill -f`.
