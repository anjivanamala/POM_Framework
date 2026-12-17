Inspect this workspace—specifically `.github/workflows/`, `secrets-manifest.yaml`, composite actions, scripts, and core framework folders—to reverse-engineer the end-to-end architecture, execution pipeline, and secret/artifact orchestration flow.

Build an interactive, animated browser-based presentation in a self-contained `temp-deck/index.html` file. Do NOT run any git commands (no git init, status, add, commit, or push).

### Security & Sanitization Rules
- Derive all diagrams and explanations strictly from the actual code implementation.
- **Strictly redact** any real secret values, tokens, passwords, internal URLs, or proprietary hostnames—only show structural flow, file names, action names, and placeholder secret keys.

### Presentation Structure & Design
1. **Modern Dark UI:** Deep slate background (`#0f172a`), elevated slide cards (`#1e293b`), clean typography, smooth CSS slide transitions, top progress bar, slide counter (`1 / N`), Previous/Next buttons, and Left/Right arrow keyboard navigation.
2. **Slide Breakdown:**
   - **Slide 1 (Title):** High-level architecture overview and tech stack badges discovered from the repo.
   - **Slides 2–N (Workflows & Architecture):** Auto-generated Mermaid diagrams covering the end-to-end pipeline, secret fetching/Vault integration, composite actions/orchestration, and artifact sharing/execution.
   - **Final Slide (Summary):** Key architectural highlights, security/Vault design benefits, and execution takeaways.

### Animated Mermaid Diagrams & Custom Icons
1. **Mermaid Setup:** Load Mermaid v11 via ESM CDN (`https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.esm.min.mjs`) with `securityLevel: 'loose'` and `theme: 'dark'`.
2. **Flowing Arrows:** Style all Mermaid connector paths (`.flowchart-link`, `.edgePath path`) with `stroke-dasharray: 8, 6` and a continuous CSS `@keyframes` `stroke-dashoffset` animation so data flow arrows move smoothly in real time.
3. **Inline SVG Icons:** Embed crisp, inline `<svg>` icons (not external icon fonts) directly inside Mermaid node labels for:
   - **GitHub** (Octocat logo) for repositories, workflows, and actions.
   - **HashiCorp Vault** (Vault triangle/lock icon) for secret stores and credential retrieval.
   - **Folders / Files** (folder/document icon) for manifests, configs, and artifacts.
4. **Hidden Slide Fix:** Render all slides visibly first or trigger `mermaid.run()` / SVG viewBox recalculation when switching slides so hidden slides never render at `0px` width or clipped.

### Interactive Features
- Include a **Pause / Resume Flow** toggle button on each diagram slide to control the arrow animation.
- Make Mermaid nodes clickable so clicking any node highlights it and displays a brief architectural explanation of that component/file in a detail card below the diagram.

### Verification & Packaging
- Validate that `temp-deck/index.html` has valid HTML/JS/Mermaid syntax.
- Package `temp-deck/index.html` into `presentation.zip` in the root workspace folder using a local terminal command (`zip -r` or `Compress-Archive`), then remind me to delete `temp-deck/` and `presentation.zip` once copied so the repository stays clean.
