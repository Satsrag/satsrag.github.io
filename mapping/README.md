# Mapping inventory page

Static reference and editing page for preparing the UTN57 ↔ ZVVNMOD mapping Map.

## Contents

- `data/utn57-written-units.html`: the rendered Hudum Written units table from Mongolian Font Builder.
- `data/zvvnmod-unicode-names.csv`: the authoritative ZVVNMOD name inventory snapshot.
- `data/zvvnmod-codes.json`: browser data grouped by base written-unit ID and joining position.
- `data/utn57-written-units.csv`: generated browser target catalogue, including UTN format controls.
- `data/zvvnmod-utn57-map.csv`: the sole reviewed relation authority: 146 two-sided main and particle runtime rows, byte-identical to an unedited browser download and published for byte-for-byte synchronization with the Rust generator input.
- `data/mongfontbuilder-particles.json`: exact Mongfontbuilder particle dictionary snapshot used by the particle generator.
- `data/mongfontbuilder-aliases.json`: exact Mongfontbuilder alias dictionary used to derive nominal Unicode code points.
- `data/particle-shaping-observations.json`: recorded Mongfontbuilder HarfBuzz glyph output and meco raw ZVVNMOD output for each MNG particle pattern.
- `data/chachlag-shaping-observations.json`: pinned paired observations for basic, standalone-onset, and connected chachlag sequences.
- `data/zvvnmod-utn57-particles.csv`: generated particle identity/context scaffold and provenance metadata; relation values are joined by ID from the sole runtime mapping CSV.
- `assets/writtenunits-Regular.ttf`: UTN57 written-unit display font from Mongolian Font Builder.
- `assets/zvvnmod.ttf`: generated from meco's formal `zvvnmod.sfd`.

The browser derives the 106-row main workbench from the sole runtime relation CSV plus the source and target inventories. Seven currently unmatched inventory items are added as one-sided rows at load time; they are not stored in a second mapping file.

The reviewed relation preserves both `AA_FINA → Aa:isol` and `AA_FINA → Aa:fina` as equal-source positional candidates without an unconditional `A_MEDI AA_FINA → Aa:fina` collapse (aligned with `mongol-norm` 0.5.0 single-pass expansion, where `Aa:fina` is the bare connected `AA_FINA` swash and bowed `<bowed> + A + Aa` sequences contract during normalization). This defines the compatible-consumer contract: first apply longest match, then prefer the candidate for the matched span's actual word position; when that position has no candidate, fall back to the unique target whose overall position matches the source sequence's theoretical position.

## Mapping CSV workflow

Generate the initial name-matched rows from both checked-in inventories:

```bash
python3 mapping/scripts/generate-default-mapping.py
python3 mapping/scripts/generate-particle-mapping.py
node mapping/scripts/generate-runtime-mapping.mjs
```

ZVVNMOD catalogue IDs and mapping values use the Rust constant names; PUA code points remain catalogue metadata. Mapping rows use one shared ordered-sequence CSV contract:

```csv
id,sources,targets,note
source:A_INIT,A_INIT,A:init,
particle:37,D_INIT A_MEDI I_MEDI AA_FINA,D:init A:medi G:fina,
```

The runtime mapping CSV always contains both non-empty ordered sides; their lengths remain independent. Inventory-derived workbench rows may be source-only or target-only, but never both empty. The browser can add, remove, reorder, or replace values on either side. The checked-in Git rows are the Restore baseline, and `direct`, `unmapped`, and `special` are runtime display states derived by comparing the current row with that baseline; they are not serialized.

The UTN57 target inventory combines positional written units from `utn57-written-units.html` with format controls from `utn57-format-controls.json`. Both `Nirugu` (U+180A) and `MVS` (U+180E) are non-positional targets with `position: "control"`. Nirugu maps directly from the ZVVNMOD `NIRUGU` code; `MVS` remains in the target inventory for detached-suffix boundaries, while chachlag `Aa:isol` synthesizes its own leading `MVS` during normalization (`mongol-norm` 0.4.2+).

The browser download combines main and particle rows whose two ordered sides are non-empty into `zvvnmod-utn57-map.csv`. Its metadata comment contains the exact Git baseline SHA-256 digest, and import rejects a CSV made against a different baseline. This downloaded file is the runtime relation authority and can be copied without conversion to `zvvnmod-utn57/data/zvvnmod-utn57-map.csv`. Source and target catalogues are always derived from their inventories and are not duplicated in the runtime CSV.

## Chachlag mapping observations

The checked-in probes pair pinned Mongfontbuilder shaping with pinned meco observations. Mongfontbuilder confirms that a chachlag uses narrow MVS followed by `Aa:isol`. A standalone nominal probe is not automatically a mapping rule: the published rules come from connected final-shape observations plus UTN's explicit onset variants. In particular, `j.isol` is an explicit `chachlag_onset`, while initial-looking standalone N/W/H/G/M/L/S/R probes are diagnostic only.

The published chachlag onset-plus-suffix shape mappings are:

```text
N_AA_FINA                   → N:fina  + Aa:isol
I_ISOL + AA_FINA           → I:isol  + Aa:isol
I_FINA + AA_FINA           → I:fina  + Aa:isol
U_FINA + AA_FINA           → U:fina  + Aa:isol
H_FINA + AA_FINA           → H:fina  + Aa:isol
HX_AA_FINA                  → Hx:fina + Aa:isol
M_FINA + AA_FINA           → M:fina  + Aa:isol
L_FINA + AA_FINA           → L:fina  + Aa:isol
S_FINA + AA_FINA           → S:fina  + Aa:isol
R_FINA + AA_FINA           → R:fina  + Aa:isol
```

UTN's syllabic phase selects special onset shapes for N/J/W/H/G. M/L/S/R do not need a `chachlag_onset` substitution: their ordinary connected final written units remain before the narrow MVS. The sequence rows therefore use the actual UTN written-unit shapes rather than nominal-letter labels or implementation-specific meco raw codes. For example, meco observes `S_MEDI` in one vendor path while UTN emits `S:fina`; the semantic mapping uses authoritative `S_FINA`.

`N_AA_FINA` and `HX_AA_FINA` remain direct rows because the authoritative ZVVNMOD inventory has no standalone `N_FINA` or `HX_FINA` constants. FVS-selected A/Aa/G outputs are not promoted into independent ZVVNMOD chachlag mappings, and the reviewed `I_MEDI + AA_FINA → G:fina` decomposition remains a standalone shape mapping only.

A complete standalone `AA_FINA` remains `Aa:isol`; it does not by itself prove an omitted MVS. Raw Delehi/meco output is retained as implementation-specific evidence and is not promoted into rows such as `N_INIT + AA_FINA` or `J_MEDI + AA_FINA` merely from a nominal probe.

Rebuild the 38 observations with Docker and the pinned Mongfontbuilder development environment:

```bash
uv run --group dev python /path/to/satsrag.github.io/mapping/scripts/capture-chachlag-observations.py \
  --mongfontbuilder /path/to/mongfontbuilder \
  --meco /path/to/meco \
  --output /path/to/satsrag.github.io/mapping/data/chachlag-shaping-observations.json \
  --check
```

The chachlag capture validates both pinned revisions and tracked cleanliness, then builds the font and meco JAR only from temporary `git archive HEAD` exports. Untracked worktree files cannot enter either build. Successful writes use an atomic same-directory replacement; `--check` never rewrites the snapshot.

## Particle mapping generation

The page appends 47 MNG particle patterns from Mongfontbuilder below the editable workbench. The recorded observations were produced by:

1. building Mongfontbuilder's Hudum test font with its own `MongFeaComposer` and `ufo2ft` pipeline;
2. shaping every MNG particle nominal sequence with HarfBuzz to obtain UTN57 glyph/written-unit shapes;
3. converting the same nominal sequence through meco's `delehi → zvvnmod` path;
4. retaining those meco outputs as implementation-specific, checksum-locked provenance rather than treating them as the editable mapping;
5. deriving the initial editable ZVVNMOD sequence from UTN57 shape semantics and omitting shapes without a unique ZVVNMOD counterpart;
6. removing leading particle context (`MVS` in the UTN model and `NNBSP` in a 2010/vendor-side model) from the compact mapping body.

The observations can be independently rebuilt. With Docker available, run the capture script inside the pinned Mongfontbuilder development environment:

```bash
cd /path/to/mongfontbuilder
uv run --group dev python /path/to/satsrag.github.io/mapping/scripts/capture-particle-observations.py \
  --mongfontbuilder /path/to/mongfontbuilder \
  --meco /path/to/meco \
  --output /path/to/satsrag.github.io/mapping/data/particle-shaping-observations.json \
  --check
```

The capture script rejects dirty checkouts or either checkout unless `HEAD` is exactly Mongfontbuilder `539b455075486f70889e6de9909eac5dea839d8a` and meco `7edff334d33fc367596d1d33406b33bccb8ddc60`. It requires the checked-in particle and alias snapshots to be byte-identical to the pinned Mongfontbuilder files, forces a fresh Hudum font build, builds meco itself in a digest-pinned Maven/JDK container, and immediately launches that artifact in a digest-pinned JRE container. It does not accept an external meco service URL or JAR. The downstream generator locks SHA-256 digests for all input snapshots and derives nominal Unicode code points from the alias snapshot, so changing raw nominal code points, HarfBuzz glyph output, meco output, source objects, or paths fails verification until the reviewed locks are intentionally updated.

Regenerate the initial compact particle rows from the reviewed snapshots and observations:

```bash
python3 mapping/scripts/generate-particle-mapping.py
```

Particle metadata rows add immutable `pattern` and `particleIndices` columns. They do not duplicate relation values:

```csv
id,pattern,particleIndices
particle:07,i y a r,0 1
```

The browser joins these 47 metadata rows by ID with the `sources`, `targets`, and `note` fields stored exclusively in `zvvnmod-utn57-map.csv`. The two runtime ordered sequences are independently editable and may have different lengths.

## Font regeneration

From a meco checkout:

```bash
./mapping/scripts/generate-zvvnmod-font.sh /path/to/meco
```

The checked-in font was generated from meco commit `7edff334d33fc367596d1d33406b33bccb8ddc60` with FontForge 20230101 in a digest-pinned Ubuntu 24.04 image. The script rejects a different meco revision or output checksum.

See [`NOTICE.md`](NOTICE.md) for sources and licenses.
