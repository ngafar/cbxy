<p align="center">
  <img src="cbxy-logo.png" alt="CBXY" width="240">
</p>

<p align="center">
  <a href="spec/0.1.0.md">Full spec (v0.1.0)</a> ·  <a href="https://cbxy-demo.ngafar.workers.dev/">Demo</a>
</p>

---

A sidecar file format for defining comic panel geometry.

## Objectives

CBXY is a [sidecar](https://en.wikipedia.org/wiki/Sidecar_file) file format that stores the coordinates of individual panels in a corresponding CBZ or CBR file. Once a comic's panels are mapped out, reading software can use this information to create a guided, panel-by-panel reading experience.

## Example

A `.cbxy` file is a ZIP archive of JSON files (same idea as CBZ, but with metadata instead of images).

```text
book.cbz                         book.cbxy
├── page-001.jpg                 ├── page-001.json
├── page-002.jpg                 ├── page-002.json
└── page-003.jpg                 └── page-003.json 
```

Coordinates are expressed as normalized fractions of the page (0–1), so they remain valid if the page is resized. The order of panels in the array determines the reading order.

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

## Comparison with Other Formats

There appears to be no other open standard for mapping comic panels. The closest point of comparison is Amazon's Kindle Comic Creator. However, its underlying format is proprietary and limited to the Kindle ecosystem.

## Getting Started

The following tools are available for working with CBXY files.

- [cbxy-toolkit](https://github.com/ngafar/cbxy-toolkit) — A Python library with a web interface for creating, editing, and previewing CBXY files.
