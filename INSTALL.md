# Installation

[Japanese](INSTALL.ja.md) | **English**

This guide explains how to install imozuru-muse-wrappers (the Muse wrappers for imozuru and imogui).
The upstream skills themselves are not included in this repository, so fetch them from the upstream repository at the pinned commit and place them alongside the wrappers.

## Prerequisites

- Muse's custom skills directory (`~/workspace/custom-skills/` by default) is available
- Python 3.10 or later is required to run the upstream scripts (an upstream requirement)
- Git is available for downloading and installing the files

## Supported upstream version

- Repository: https://github.com/MaryCache/imozuru
- Version: 3.0.0 (tag v3.0.0)
- Pinned commit: `21740091581f35d6d6e15dfa4c31b7fa84581c59`

If you use a different commit, the wrappers' interpretations may diverge from the upstream instructions. Start by installing the upstream skills at the pinned commit.

## Steps

1. Fetch the upstream repository.

   ```bash
   git clone https://github.com/MaryCache/imozuru /tmp/imozuru-upstream
   cd /tmp/imozuru-upstream
   git checkout 21740091581f35d6d6e15dfa4c31b7fa84581c59
   ```

2. Copy the upstream skills without modifying them. Use `$SKILLS` to refer to the destination directory (default: `~/workspace/custom-skills`).

   ```bash
   cp -R /tmp/imozuru-upstream/skills/imozuru "$SKILLS/imozuru"
   cp -R /tmp/imozuru-upstream/skills/imogui  "$SKILLS/imogui"
   ```

3. Place the wrappers from this repository next to them.

   ```bash
   cp -R imozuru-muse "$SKILLS/imozuru-muse"
   cp -R imogui-muse  "$SKILLS/imogui-muse"
   ```

   The final layout has these four folders side by side (the sibling layout is required, because imogui references `../imozuru/` via a relative path).

   ```text
   $SKILLS/
     imozuru/        (upstream, unmodified)
     imogui/         (upstream, unmodified)
     imozuru-muse/   (this repository)
     imogui-muse/    (this repository)
   ```

4. Verify the integrity of the wrapper files (optional).

   ```bash
   sha256sum -c SHA256SUMS.txt
   ```

   Note: SHA256SUMS.txt contains checksums for the wrapper files in this repository. Run the command above from this repository's directory before step 3.

5. Confirm that `imozuru-muse` and `imogui-muse` appear in Muse's skill search.

## Operational notes (Muse-specific)

- On the Muse VM, hostnames resolve to addresses in 198.18.0.0/15 (a reserved range), so set `IMOZURU_ALLOW_FAKE_IP=1` per invocation when calling the upstream `fetch.py` / `watch.py` (stated in the wrappers; do not set it on other machines).
- `chain.py` is designed to use OpenAlex's shared quota for requests without an API key; if OpenAlex returns 429, switch to the fallback procedure (stated in the wrappers).
- The wrappers are written on the assumption that `dashboard.py --serve` is not used.
- Gear 3's `experiment.py` is designed to execute code within a topic. If you use it, inform the user of this behavior (stated in the wrappers).
