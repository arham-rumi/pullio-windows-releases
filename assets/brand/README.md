# Pullio horizontal wordmark

The existing P icon with only **Pullio** beside it. The blue icon and cyan dot keep their
original paths, colors and square icon canvas.

- `pullio-wordmark-light.svg` / `.png`: dark lettering for a light background.
- `pullio-wordmark-dark.svg` / `.png`: light lettering for a dark background.
- `pullio-wordmark-preview.png`: both variants on example backgrounds.

SVG lettering is outlined; no external fonts, scripts or image files are needed. PNGs have
transparent backgrounds and are exported at three times the SVG size. Reuse these assets
across Pullio repositories without stretching their proportions.

For a root README in a repository with this same asset folder:

```html
<p align="center">
  <picture>
    <source
      media="(prefers-color-scheme: dark)"
      srcset="assets/brand/pullio-wordmark-dark.svg"
    />
    <img src="assets/brand/pullio-wordmark-light.svg" alt="Pullio" width="320" />
  </picture>
</p>
```
