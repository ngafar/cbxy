---
title: "CBXY"
description: "CBXY is a sidecar file format for defining comic panel geometry."
---

CBXY is a sidecar file format that stores the coordinates of individual panels in a corresponding CBZ or CBR file. Once a comic's panels are mapped out, reading software can use this information to create a guided, panel-by-panel reading experience.

The comic archive is never modified. The `.cbxy` file sits beside it, the way subtitle files sit beside videos. It is a ZIP archive of JSON files — the same idea as a CBZ, but with metadata instead of images:

```text
book.cbz                         book.cbxy
├── page-001.jpg                 ├── page-001.json
├── page-002.jpg                 ├── page-002.json
└── page-003.jpg                 └── page-003.json
```

Coordinates are plain fractions of the page (0–1), so they stay valid if the page is resized. The order of panels in the array is the reading order. A page document looks like this:

```json
{
  "page": "page-001.jpg",
  "width": 1680,
  "height": 2583,
  "panels": [
    { "x": 0.035, "y": 0.058, "w": 0.388, "h": 0.286 },
    { "x": 0.437, "y": 0.058, "w": 0.526, "h": 0.287 }
  ]
}
```

There is no other open standard for mapping comic panels that we know of. The closest point of comparison is Amazon's Kindle Comic Creator, but its format is proprietary and limited to the Kindle ecosystem.

The whole format is specified on [one page]({{< relref "spec" >}}). Nothing in it requires more than a ZIP reader and a JSON parser, in any language.

Tools for working with CBXY files live in [cbxy-toolkit](https://github.com/ngafar/cbxy-toolkit), a Python library with a web interface for creating, editing, and previewing CBXY files.