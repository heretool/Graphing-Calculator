# Contributing

Thanks for your interest in improving Graphing Calculator! This project is intentionally simple — a single dependency-free `index.html` — and contributions that keep it that way are especially welcome.

## How to contribute

1. **Fork** the repository and create your branch from `main`:
   ```bash
   git checkout -b feature/my-improvement
   ```
2. **Make your changes.** Since everything lives in `index.html`, please keep the code style consistent with the surrounding code (no semicolon-heavy reformatting, no build tooling introduced without discussion first).
3. **Test manually** by opening `index.html` in a browser (or serving it with `python3 -m http.server`). Check:
   - Adding/removing/editing equations
   - Explicit, vertical, and implicit equation types
   - Sliders for parameters
   - Pan (drag) and zoom (scroll wheel / pinch)
   - Root, intercept, and intersection markers
   - Export PNG and Copy Link buttons
   - Mobile/touch behavior, if possible
4. **Commit** with a clear message describing what changed and why.
5. **Open a Pull Request** against `main`, describing:
   - What problem it solves / what feature it adds
   - How you tested it
   - Any screenshots or GIFs for UI changes

## Reporting bugs

Please open an issue with:
- Steps to reproduce
- Expected vs. actual behavior
- Browser and OS
- Screenshots if relevant

## Feature requests

Open an issue describing the use case. If it fits the project's goal of staying small and dependency-free, we're happy to discuss implementation approaches.

## Code style

- Plain JavaScript (ES5-leaning syntax is currently used throughout — please match it unless a broader modernization is discussed first)
- No external libraries/frameworks unless explicitly agreed on in an issue/PR discussion
- Keep functions small and focused, following the existing naming conventions (`camelCase`, short descriptive names)

## Code of Conduct

Be respectful and constructive. We want this to be a welcoming project for contributors of all experience levels.
