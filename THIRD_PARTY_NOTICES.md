# Third-party notices

Xeon Studio's own project code is licensed under GPL-3.0-only; see [LICENSE](LICENSE). The libraries listed below are separate third-party components. Their licenses remain applicable to those components and are not replaced by Xeon's project license.

## Components loaded by Xeon Studio

| Component | Version | How Xeon uses it | License |
|---|---:|---|---|
| [Monaco Editor](https://github.com/microsoft/monaco-editor) | 0.52.2 | Browser code editor, loaded from jsDelivr | MIT |
| [JSZip](https://github.com/Stuk/jszip) | 3.10.1 | Project ZIP import/export, loaded from jsDelivr | MIT (JSZip offers a choice of MIT or GPL-3.0; this project elects MIT for this component) |
| [Pyodide](https://github.com/pyodide/pyodide) | 0.26.4 | Browser-based Python runtime, loaded on first Python run | MPL-2.0 |

## License texts and notices

- [Monaco Editor MIT license](licenses/MONACO-MIT.txt)
- [Monaco Editor bundled third-party notices](licenses/MONACO-THIRD-PARTY-NOTICES.txt). Monaco's distribution includes additional third-party components and their notices; retain this file when redistributing the corresponding Monaco distribution.
- [JSZip MIT license](licenses/JSZIP-MIT.txt)
- [Pyodide MPL-2.0 license](licenses/PYODIDE-MPL-2.0.txt)

Pyodide's runtime and its bundled or separately installed packages may contain additional third-party software with their own license terms. Check the package metadata and notices for the exact Pyodide build and any packages you add; this inventory identifies the Pyodide runtime license and is not a complete bill of materials for every transitive component.

## Redistribution reminder

When redistributing Xeon Studio, retain the applicable third-party copyright and license notices for the components you redistribute. The fact that Xeon Studio's own code is GPL-3.0-only does not convert separately licensed third-party components to GPL. This inventory reflects the external dependencies currently referenced by `index.html`; update it whenever dependencies or versions change.
