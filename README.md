# 5️⃣4️⃣ Xeon Studio

### A coding workspace that runs in your browser.

[**Visit the Xeon homepage**](https://supermegaultrasword.github.io/Xeon/) · [**Open the coding workspace**](https://supermegaultrasword.github.io/Xeon/studio.html) · [Report a bug](https://github.com/supermegaultrasword/Xeon/issues/new?template=bug_report.yml) · [Request a feature](https://github.com/supermegaultrasword/Xeon/issues/new?template=feature_request.yml)

**Free to try · Browser-based · No installer required**

---

## What is Xeon Studio?

Xeon Studio is an experimental, browser-based coding workspace. It brings code editing, project organization, live previews, and browser-based Python into one interface.

It is being developed for curious beginners, students, hobbyists, and experienced developers who want a lightweight workspace they can open from a browser.

> **Project status:** Early preview / active development. Xeon Studio is not yet a production-grade replacement for a full desktop IDE. Features and compatibility may change.

## Try it

Start at the [Xeon Studio homepage](https://supermegaultrasword.github.io/Xeon/) for the feature overview and getting-started guide, or [open the coding workspace directly](https://supermegaultrasword.github.io/Xeon/studio.html).

No account or installer is currently required. A modern browser and an internet connection are recommended because the editor and Python runtime are loaded from external CDNs.

## Features

- **Monaco Editor** — code editing with syntax highlighting.
- **Project workspace** — create and switch between projects.
- **File explorer** — create, rename, and delete files, including files in folders.
- **Live preview** — run HTML, CSS, and JavaScript in a sandboxed preview.
- **Browser-based Python** — run Python in the browser using Pyodide.
- **Terminal simulator** — try workspace commands such as `help`, `ls`, `cat`, and `python`.
- **JavaScript console** — inspect messages and errors from the preview.
- **Project portability** — import and export project ZIP files.
- **Restore points** — restore saved workspace states when available.
- **Local persistence** — workspace data is saved in the browser's local storage.

## Download or run it yourself

### Option 1: Use the hosted version

Open [Xeon Studio](https://supermegaultrasword.github.io/Xeon/).

### Option 2: Download the source

1. Open the [Xeon repository](https://github.com/supermegaultrasword/Xeon).
2. Select **Code → Download ZIP**.
3. Extract the ZIP file.
4. Open `index.html` in a modern browser.

You can also clone the repository:

```bash
git clone https://github.com/supermegaultrasword/Xeon.git
```

Then open the `index.html` file in your browser.

## Important limitations

Xeon Studio is currently a browser application, not a native desktop application.

- The built-in terminal is a **simulator**, not a real operating-system shell. It cannot run arbitrary macOS, Windows, or Linux commands.
- Projects are stored in the current browser's local storage. They do not automatically sync between devices or browsers.
- Export important work regularly. Clearing browser data can remove locally stored projects.
- Python runs in the browser through Pyodide; the runtime must be downloaded and may take time to initialize.
- Monaco Editor, Pyodide, and ZIP support rely on external CDN-hosted libraries, so some features require an internet connection.
- This preview does not provide a hosted backend, team collaboration, or cloud project storage.

## Privacy and data

The current version stores workspace data locally in your browser. It does not provide an account system or cloud synchronization. Some libraries are fetched from third-party CDNs when the application loads or when a feature is used. Do not put passwords, API keys, or other secrets into projects you intend to share publicly.

## Feedback and contributing

Found a problem? [Open a bug report](https://github.com/supermegaultrasword/Xeon/issues/new?template=bug_report.yml).

Have an idea? [Suggest a feature](https://github.com/supermegaultrasword/Xeon/issues/new?template=feature_request.yml).

Want to help improve Xeon? Read [CONTRIBUTING.md](CONTRIBUTING.md).

## Roadmap

The long-term goal is to grow Xeon into a dependable, accessible coding platform. Priorities will be shaped by testing and community feedback. Potential areas of work include:

- More reliable project storage and backup options
- Better onboarding and beginner-friendly guidance
- Broader language and tooling support
- Accessibility and responsive-layout improvements
- Stronger testing, documentation, and release processes

## License

Xeon Studio's original project code is licensed under the **GNU General Public License v3.0 only (GPL-3.0-only)**. See [LICENSE](LICENSE) for the full license text.

When distributing a modified version of Xeon Studio, you must provide recipients with the corresponding source code under GPL-3.0, along with the required notices. You may use, modify, and redistribute the project under the license terms.

## Third-party components

Xeon Studio uses separately licensed third-party libraries. Their licenses remain separate from Xeon's GPL-3.0-only license. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and the `licenses/` directory for component versions, license texts, and required notices.
