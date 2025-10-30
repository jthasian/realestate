## Copilot / AI agent instructions — realestate

Repository state: at the time of generation this workspace is empty (no source files were found). These instructions are written to help an AI agent quickly discover the project's architecture, workflows, and conventions *once* files are present. Follow the discovery checklist below first, then apply the project-specific rules.

### Quick discovery (what to run first)
Run these PowerShell commands to locate common manifests and entry points (use the one that matches the project):

```powershell
Get-ChildItem -Recurse -Force -Include package.json,pyproject.toml,requirements.txt,setup.py,Procfile,Dockerfile,Makefile,*.sln,*.csproj | Select-Object -ExpandProperty FullName
Get-ChildItem -Recurse -Force -Include README.md,docs/**,src/**,app/** | Select-Object -ExpandProperty FullName
```

If you find a `package.json`, inspect its `scripts` first; if you find a `.sln`/`.csproj`, prefer `dotnet build`/`dotnet test`.

### High-value places to open
- `package.json` — top-level scripts and dependencies (frontend/backends). Example: run `npm run build` if present.
- `pyproject.toml` / `requirements.txt` — Python projects and test tooling (pytest, tox).
- `Dockerfile` / `docker-compose.yml` — container entrypoints and environment assumptions.
- `Makefile` — canonical developer tasks.
- `.github/workflows` — CI steps show how the project builds/tests/lints in CI.

### How to merge into an existing copilot-instructions.md
- Preserve existing bullet points and examples. Add a short "Agent actions" section at the end with any new discovery commands or environment steps you used.
- If the repository already documents build/test commands, prefer those exact commands over generic ones.

### Concrete agent actions when code exists
1. Find the primary language by checking manifests (node, python, dotnet, go).
2. Run the project's canonical build command (from `package.json`/`Makefile`/`.github/workflows`) in a dry-run fashion (do not deploy).
3. Run unit tests using the project's test runner; report failures and stop until you can read failing traces.

### Project-specific conventions to capture (what to look for and document)
- Monorepos: look for `packages/` or `apps/` and per-package `package.json`.
- Backend APIs: look for `src/server`, `app/`, or express/fastapi/bootstrap files — open the file that wires middleware (usually `index.ts`, `app.py`, `Program.cs`).
- Environment config: prefer `.env.example`, `config/*.yaml` and Docker `ENV` lines; document required env vars and how to run locally.

### If the repository is empty or missing docs
- Add a short README section (or open an issue) listing: primary language, build command, test command, and where the app entrypoint is. Keep to 3–5 bullet facts.

### When you finish edits
- Run the same discovery commands to ensure no new files break assumptions.
- Add a 2–3 line change note at the top of this file describing what you changed and why.

---
If you want, I can (a) generate a starting `README.md` and basic CI pipeline for the most likely stack (select: Node/React, Python/FastAPI, .NET), or (b) re-run the discovery commands after you add files. Which would you like?
