# The Little Library Playtest

Public compiled browser playtest home for **The Little Library**, an On The Averages game.

- **Private source:** `On-The-Averages/the-little-library` (not published here)
- **Playtest URL (once Pages is enabled):** https://<scrubbed-url-domain>/little-library-playtest/
- **Current status:** Landing page only; **no playable Godot build is deployed**.

## Publish a verified compiled build

1. In the private source repository, run the `Web playtest build` workflow on the intended commit and verify it succeeds.
2. Download its `little-library-web-playtest` artifact, extract it, and confirm `index.html`, `.wasm`, `.pck`, and required companion files are present. Check `build_info.txt` if supplied.
3. Replace this repository's placeholder `index.html` with the compiled `index.html`, and upload all compiled files together at the repository root. **Do not upload the Godot source, credentials, secrets, or internal documents.**
4. Enable GitHub Pages using **Settings → Pages → Source: GitHub Actions**. The included `pages.yml` workflow will deploy on pushes to `main`.
5. Verify the Pages deployment succeeded and test the actual link on desktop and iPhone. Godot Web may require browser/WebGL support and iPhone sensor permissions.

The current Godot source is a static architectural blockout, not the earlier interactive HTML falling-books prototype.

## Publication policy
Only compiled builds explicitly approved by Kyle may be published. A public site is accessible to anyone with the link and may be indexed. Do not publish private project source. No paid services or subscriptions are authorized.
