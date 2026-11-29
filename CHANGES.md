# Changes

Working notes for the local change on branch `perf/downblur-background`. This file
records the findings, the rationale and the install plan. It is separate from
`CHANGELOG.md`, which tracks released versions.

## 1. Background blur on a downscaled frame

### Finding

`EffectProcessor._apply_background_effect` blurred the full-resolution frame for the
`background_blur` and `bokeh` modes. On 1080p footage this was the largest per-frame cost
in those modes:

| Stage (1080p, median per frame) | Before | After |
|---|---|---|
| Background blur, `background_blur` | ~15 ms | ~3 ms |
| Background blur, `bokeh` | ~45 ms | ~4 ms |
| End-to-end `process()`, `background_blur` | ~46 ms (estimate) | ~32 ms |
| End-to-end `process()`, `bokeh` | ~77 ms (estimate) | ~31 ms |

Measured on a real 1920×1080, 406-frame recording (H.264, yuv420p). The "before"
end-to-end numbers come from a separate benchmark script (stage sums), so they are
approximate. The "after" numbers come from calling the patched `process()` directly.

### Rationale

- The background is low-frequency. Blurring a 4× downscaled copy and scaling back up
  produces an image that is visually indistinguishable from the full-resolution blur. On
  the test recording, the mean absolute difference was 0.32 levels (background_blur) and
  0.16 (bokeh), on a 0–255 scale. A visual check of the PNG pairs found no difference.
- The downscale factor is applied to sigma as well (`sigma / scale`), so the effect
  strength is unchanged.
- The foreground mask still decides the person's edge at full resolution, so the boundary
  stays sharp.
- The change is confined to the two blur modes. `background_replace`, `green_screen` and
  `beauty` are untouched.

### Known differences

- The minimum sigma floor (`max(0.5, …)`) now applies after scaling. This only matters at
  very low intensity.
- Bokeh's highlight character (bright discs) is not reproduced by a plain Gaussian, at
  either resolution. This is a property of the original implementation, not of this change.

### Not done

- No unit test was added for blur output. `tests/test_effects.py` passes (8/8) but does not
  cover this path.
- The composite (`_composite`, ~20 ms at 1080p) is now the largest remaining cost. It was
  not changed.
- The OpenCL/`UMat` path was evaluated and rejected for these modes. It only helps the
  bilateral filter, which is used by beauty mode only.

### Commit

`13c7128` — *Blur background on a downscaled frame for background blur and bokeh*.

## 2. Installing the change on this machine

### Current state

- The AUR package `link-studio 1.0.4-1` is installed system-wide (`/usr/bin/link-studio`,
  `/usr/lib/python3.14/site-packages/link_studio`, system `.desktop` file in
  `/usr/share/applications`).
- It was running at the time of inspection.
- The shared state directory `~/.local/state/link-studio/` holds the log file.
- `~/.local/bin` is ahead of `/usr/bin` in `PATH`.

### Conflicts

| Script | Writes to | Conflict with AUR package |
|---|---|---|
| `scripts/run-dev` | `./.venv` in the repo, runs `python -m link_studio` with `PYTHONPATH=src` | None. It does not touch `/usr/bin`. It does not create a `link-studio` launcher. |
| `scripts/install-user` | `~/.local/share/link-studio/venv`, `~/.local/bin/link-studio`, user `.desktop`, icons and metainfo | Yes. A second copy is installed beside the package. The user launcher shadows `/usr/bin/link-studio` (because `~/.local/bin` comes first). Two desktop entries exist with the same ID, and the user one takes precedence. |

No config conflict was found: no `~/.config/link-studio` directory exists, and state is shared
through the same log file.

### Rationale for the order

1. Run the change from the repo first with `run-dev`. This is non-destructive and leaves the
   AUR package alone, so the change can be verified in the real application before anything
   system-wide is altered.
2. Remove the AUR package before `install-user`. Keeping both leads to two launchers and two
   desktop entries competing for the same ID. The user install would work, but the result is
   ambiguous.
3. Run `install-user`. Its files are user-scoped and replace the system copies without a
   file-level clash.

### Solution (steps)

Pre-checks, read-only:

```sh
pacman -Qi link-studio            # confirm 1.0.4-1 is installed
pgrep -af link-studio             # confirm the app is closed
which -a link-studio              # current launcher resolution
```

1. Close Link Studio.
2. Verify the change with the repo code:
   ```sh
   cd ~/devel/link-studio && ./scripts/run-dev
   ```
3. Remove the AUR package (privileged, run manually):
   ```sh
   sudo pacman -R link-studio
   ```
4. Install the user build:
   ```sh
   cd ~/devel/link-studio && ./scripts/install-user
   ```
5. Verify:
   ```sh
   which -a link-studio              # expect only ~/.local/bin/link-studio
   ```

### Not verified

- The virtual-camera setup. The AUR package ships `link-studio-setup-virtual-camera`; the user
  install ships the same helper under `~/.local/bin`. Whether the v4l2 device is created
  correctly by either has not been checked. Check `scripts/setup-virtual-camera` before relying
  on it.
- The desktop entry after removal. The user `.desktop` file should replace the system one;
  confirm it in the application menu.
- Live camera behaviour. All measurements were offline, on a recorded file.

### Rollback

- The AUR package can be reinstalled with `sudo pacman -S link-studio` (or from the AUR
  again). This restores the system copy.
- Remove the user install with: `rm -rf ~/.local/share/link-studio ~/.local/bin/link-studio
  ~/.local/bin/link-studio-setup-*` and delete the user desktop/icon entries.
- The code change can be reverted with `git checkout main` on the repo, or by reverting
  commit `13c7128`.

## Backups

- `~/agentic-workspace/.backups/link-studio/effects.py.20261128-235516.bak` — `effects.py`
  before the change.
