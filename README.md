# AVB Assets

Central static asset repository for **Arul Valizers Blogs**.

## Hosting

- Repository: https://github.com/arulvalizers-rel-it/avb-assets
- Branch: `main`
- Public asset base URL: https://arulvalizers-rel-it.github.io/avb-assets/

## Directory structure

```text
avb-assets/
├── index.html
├── README.md
├── favicon.ico
├── favicon.svg
├── logo-avb.svg
└── images/
```

## Asset guidelines

- Keep filenames lowercase and use hyphens.
- Prefer optimized SVG for vector marks and PNG/WebP for raster images.
- Preserve transparent backgrounds when required.
- Do not overwrite an existing asset until its usage and compatibility have been checked.
- Use stable, versioned filenames when an update could break existing Blogger references.

## URL pattern

```text
https://arulvalizers-rel-it.github.io/avb-assets/<path>
```

Example: `https://arulvalizers-rel-it.github.io/avb-assets/favicon.ico`

## Scope

This repository is for public, static AVB website assets. Do not store credentials, private files, user data, or backend secrets here.
