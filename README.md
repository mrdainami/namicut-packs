# NamiCut packs

Public examples and, later, reusable styles, editable graphics and instructions for NamiCut.

## Current release: developer examples

These three small packs exercise installation and compatibility. They are developer examples, not the finished community-launch collection.

| Example | Contents | Purpose |
| --- | --- | --- |
| [Studio starter](examples/studio-starter) | One animated Focus card and a short usage guide | Preview, add to a video, reopen and export |
| [Shorts editing method](examples/shorts-method) | A short, generic editing guide | Instructions-only installation |
| [Source reference](examples/source-reference) | Instructions plus deliberately unsupported example source | Show external requirements and adaptation needs |

Download the `.namicutpack` files from [examples-v1.0.0](https://github.com/mrdainami/namicut-packs/releases/tag/examples-v1.0.0). In a NamiCut build with the Community Library, open **Graphics → My Library → Community → Add archive**, review the contents, choose a library folder and add it. Supported graphics can then be inserted from My Library.

## Organization

- `examples/`: readable source for developer fixtures.
- `packs/`: future polished launch collections; currently only a folder guide.
- `catalogue/examples.json`: exact example download URLs, versions, attribution and checksums.

A pack can contain several graphics and instructions. Instructions are plain files for your external agent; installing a pack does not configure KIE, HeyGen or another provider. NamiCut does not execute author installation scripts.

Creator-owned collections can live in their own repositories. Inclusion in NamiCut's curated catalogue is a separate review step. Personal/private collections can stay in local folders.

## Licence

These original examples are CC0-1.0; each includes LICENSE.txt. Future collections must declare their own licence and rights to included fonts/media. This repository contains no private NamiCut application source or personal creator workflows.
