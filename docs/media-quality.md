# Media quality update

The star uses a transparent animated WebP made from the supplied video. This keeps the same ten-second rotation loop without depending on browser video autoplay or video compositing. A still WebP is used for reduced motion. The original MP4 sources were removed from `public/` on 2026-12-02 because the site does not load them; restore them from Git history if needed.

The purple background uses a cleaned source image and a newly rendered twelve-second loop at 30 fps. Desktop output is 1920 by 1080 at CRF 16; the smaller mobile output is 1280 by 720 at CRF 18. Both use H.264 with fast start. A matching first-frame poster is used while loading and for reduced motion. The source image cleanup improves smoothness; it does not recover original photographic detail.

The cleaned source was created using the built-in image-generation tool and saved as `public/images/home-purple-texture-hq.png`. The tool returned a 941 by 1672 image. Render the videos with `scripts/render-satin-hq.py`. The source images (`home-purple-texture.jpg`, `home-purple-texture-hq.png`) and the old `purple-satin-loop.mp4` were removed from `public/` on 2026-12-02 because the site does not load them. Restore them from Git history before re-rendering.

Image edit prompt:

> Edit target: the supplied dark purple abstract satin background. Improve resolution and smoothness only. Preserve the exact large fold shapes, diagonal purple ribbons, dark negative spaces, black/deep violet palette, and original portrait 9:16 composition. Produce a high-resolution 2160x3840 version suitable as the source for an animated website background. Reconstruct clean smooth silky gradients and subtle surface definition so it looks crisp when animated and enlarged; remove JPEG blocks, grain, noise, muddy artifacts and banding. Keep the image dark and restrained so white website text stays legible. Do not add objects, stars, text, logos, patterns, new folds, dramatic lighting, or bright colors. No cropping or reframing. It should look like a faithful clean high-resolution restoration of the reference, not a redesign.

## Lossless image optimisation

On 2026-12-02, the public PNGs were processed with `oxipng -o 4 --strip safe` and JPEGs with `jpegtran -copy all -optimize -progressive`. Each candidate was checked against the original for identical decoded RGBA pixels, dimensions, and colour and orientation metadata. Only smaller candidates replaced their originals.

| Format | Files tested | Replaced | Before | After |
| --- | ---: | ---: | ---: | ---: |
| PNG | 5 | 5 | 5,451,900 B | 4,270,559 B |
| JPEG | 12 | 10 | 3,118,019 B | 3,001,205 B |

The backup of the original assets is at `../media-backup-2026-12-02/`.

## Full-film optimisation

Full films are encoded with FFmpeg and libx264 using the slow preset, H.264 High, 8-bit 4:2:0, and fast start. The original resolution, frame rate, colour metadata, and audio stream are preserved. CRF 25 is tried first. CRF 23 and then 21 are tried when the score is too low and there is still room to meet the size target.

Each replacement requires a mean VMAF of at least 95 across all frames and at least 10% savings. The three films applied so far save 24,140,210 bytes, with a lowest VMAF of 95.27. The full-film batch is still in progress.
