# Media optimisation plan

Goal: shrink images and videos without visible quality loss. Originals stay backed up.

## Baseline (2026-12-02)

| Type | Files | Size |
|---|---|---|
| MP4 (86 full films, 86 previews, 2 background loops) | 174 | 2,154.64 MB |
| WebP | 92 | 7.12 MB |
| PNG | 5 | 5.45 MB |
| JPG | 12 | 3.12 MB |

- Full films total 2,015.01 MB. Previews total 135.01 MB and already run at 0.5 to 1.4 Mbps. The two fabric background loops total 4.62 MB. Previews and background loops are excluded from this pass.
- `lib/project-media.json` references 80 full films. `lib/camera-clips.json` references the other six.
- Film player and gallery previews use separate files (`name.mp4` and `name-preview.mp4`).
- `next.config.ts` sets `images.unoptimized: true`; images ship as-is.

## Tools

`ffmpeg` (with libx264 and libvmaf), `oxipng`, `jpegtran` (jpeg-turbo). All installed with Homebrew.

## Backup

`../media-backup-2026-12-02/` (outside the Git repo) holds copies of `public/media` and `public/images`. Restore by copying them back over `public/`.

## Method

### Images (lossless only)

- PNG: `oxipng -o 4 --strip safe`.
- JPG: `jpegtran -copy all -optimize -progressive`.
- WebP, SVG and archived PDFs: untouched.
- Applied result: 8.57 MB to 7.27 MB. All 17 candidates had identical decoded pixels and 15 were smaller.

### Videos (full films only)

- Encode: H.264 High, `-preset slow`, `yuv420p`, `+faststart`. Audio stream copied. Resolution and frame rate unchanged.
- Try CRF 25. If VMAF is below 95, try CRF 23, then 21.
- Keep a result only if VMAF is 95 or higher **and** the file is at least 10% smaller. Otherwise keep the original.
- Output goes to a scratch folder first. The repo is untouched until results are reviewed.
- Prototype: CRF 25 gave -34% at VMAF 95.9. CRF 22 gave -9% at 98.1.
- Known issue: some sources are already efficient and CRF 25 can come out larger (the first file did). Those are skipped. The loop does not retry higher CRF; consider adding CRF 27 for these if savings matter.

## Steps

1. [x] Install tools.
2. [x] Back up media.
3. [x] Audit usage and specs.
4. [x] Optimise images in scratch.
5. [ ] Finish the video batch for 86 full films.
6. [ ] Review results: kept/skipped count, total saving, lowest VMAF, errors.
7. [ ] Spot-check frames and playback on a few kept films (portrait and landscape).
8. [ ] Copy kept files and optimised images into `public/`, same paths and names.
9. [ ] Run `npm run lint` and `npm run build`.
10. [ ] Check in the browser: work galleries, film player, camera showcase, fabric background, About and experience images.
11. [ ] Update `docs/media-quality.md` with the settings used.
12. [ ] Report before/after sizes per file group. Commit only on request.

## Rollback

Restore the affected files to their original paths from `../media-backup-2026-12-02/`.

## Status

The image replacements are in `public/images/`. The full-film batch is in progress in scratch.
