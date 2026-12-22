# Yehor Kaliberda

AI engineer and AI architect in Aarhus, Denmark. I have worked with AI since
2024. I design and build AI tools, and the checks around their output.

Python and TypeScript, with Claude Code as my daily tool.

## Projects

### [8000events.com](https://8000events.com): what's on in Aarhus

A live web portal in English, Danish and Ukrainian. It collects public events
from seven sources, checks each source before publishing, and links every event
to the organiser's own page.

Python · Cloudflare Workers · MapLibre · code is private

### [FixProve](https://github.com/FixProve/fixprove): catches code that AI made up

AI assistants sometimes call functions and packages that don't exist. FixProve
checks imports, calls and attributes against the packages installed in the
project. The check itself uses no AI, so the same code always gives the same
answer.

```
pip install fixprove
fixprove check /path/to/your/project
```

```
app.py:2: dependency-not-installed: fastapi_helpers.cache
app.py:4: unresolved-symbol: pd.read_exel
```

Python and TypeScript/JavaScript · on PyPI and npm · CLI and engine under MIT ·
[fixprove.dev](https://fixprove.dev)

### [Patchward](https://github.com/yehorcallmedai-maker/Patchward): finds security problems and drafts the fix

Patchward scans a repository, has Claude draft a small fix, checks the fix
without AI, and opens a draft pull request for a person to review. It never
merges anything itself.

Python · on PyPI · MIT · [patchward.dev](https://patchward.dev)

## Merged in other projects

12 pull requests in 2026, ten of them in
[MPFB2](https://github.com/makehumancommunity/mpfb2), the human generator for
Blender. Two of those are security fixes made with Patchward:
[#398](https://github.com/makehumancommunity/mpfb2/pull/398) and
[#399](https://github.com/makehumancommunity/mpfb2/pull/399). The others are in
[PyPSA-Earth](https://github.com/pypsa-meets-earth/pypsa-earth/pull/1915) and
[Aeon](https://github.com/aaronjmars/aeon/pull/235).

## Contact

[yehor@yehor.ai](mailto:yehor@yehor.ai) · [yehor.ai](https://yehor.ai) ·
[LinkedIn](https://linkedin.com/in/yehorkaliberda)
