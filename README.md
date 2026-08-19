# AI Academy Note Catcher

Single-page interactive note catcher for AI Academy Session 2,
"AI Applications Across the Enterprise" — Case Study 2, From Tinkering to Infrastructure.

Participants fill in four questions, then print, save as PDF, or download a Word copy.

## Notes

- `index.html` is fully self-contained. No build step, no dependencies, no server code.
- Everything runs in the browser. Nothing is transmitted or stored anywhere but the
  participant's own machine (answers autosave to that browser's local storage).
- Includes a print stylesheet so "Print / Save as PDF" matches the printed handout.

## Publishing with GitHub Pages

1. Create a new repository on github.com.
2. Upload `index.html` and this README (drag and drop works).
3. Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)` → Save.
4. The page goes live at `https://<user>.github.io/<repo>/` in about a minute.
