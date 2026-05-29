# Phase Contrast — PowerPoint Content Add-in

Embeds the live Phase-Contrast (bipolar gradient phase encoding + VENC/aliasing)
visualization, hosted on GitHub Pages, inside a PowerPoint slide.

## Host on GitHub Pages

1. Repo: `juveniusm/phasecontrast` (public).
2. Published tree:
   ```
   /index.html
   /addin/icon-64.png
   /addin/icon-128.png
   /addin/manifest.xml
   ```
3. Repo **Settings -> Pages**: source = `main` branch, `/` (root).
4. After Pages builds, verify these return 200:
   - `https://juveniusm.github.io/phasecontrast/index.html`
   - `https://juveniusm.github.io/phasecontrast/addin/icon-64.png`
   - `https://juveniusm.github.io/phasecontrast/addin/icon-128.png`

## Sideload the add-in (Windows)

The trusted catalog `C:\OfficeAddins` (share `\\localhost\OfficeAddins`) is already
registered in PowerPoint. To install:

1. Copy `addin\manifest.xml` into the catalog as `phasecontrast-manifest.xml`.
2. **Restart PowerPoint** (only needed when adding a brand-new manifest filename).
3. **Insert -> Get Add-ins -> SHARED FOLDER** tab -> select **Phase Contrast** -> **Add**.

## Notes

- Manifest GUID is `eb0325ca-75b6-44e2-8a8e-ec37ad381e77` (unique vs the other
  catalog add-ins so they coexist). Change it if you fork.
- `SourceLocation` and the icon URLs must be HTTPS — GitHub Pages serves both.
- Icons are placeholders copied from the Gradient Echo add-in; swap them for a
  distinct Phase Contrast icon if desired.
