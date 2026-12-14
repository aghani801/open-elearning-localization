# LearnLocalize

Compare, edit and review multilingual learning resources locally, with JSON translation QA, glossary checks and WebVTT subtitle review. Part of OpenLearning Tools, an early-stage open-source collection.

[Launch on GitHub Pages](https://aghani801.github.io/open-elearning-localization/) (requires Pages deployment) · [Source example](examples/source.json) · [Target example](examples/target.json) · [VTT sample](examples/sample.vtt) · [Automated checks](https://github.com/aghani801/open-elearning-localization/actions)

![Workflow diagram](docs/workflow.svg)

## Run locally

Run `python3 -m http.server 8000 --bind 127.0.0.1` in the repository and open http://127.0.0.1:8000. Load the sample, review findings, edit the target strings and apply edits to recheck. No installation or API key.

## Functionality and limits

- Compare nested JSON objects of string values, identify missing and extra keys, changed placeholder multisets and glossary inconsistencies.
- Edit target strings with automatic text direction. Export aligned JSON and a QA report. Export follows source keys; target-only keys are omitted.
- Review WebVTT headers, timing, overlap, blank cues and heuristic reading speed. Not a full VTT parser or validator.
- No automatic translation or linguistic assessment. Arrays and non-string values are unsupported. Maximum 2,000 strings, 20 levels and 200 glossary pairs. Glossary matching is approximate.

## Development

Node.js 22 or later: `npm test` and `npm run check`. No runtime dependencies. Data stays in browser memory; export before refresh. Source checks are heuristic, not malware certification. See [SECURITY.md](SECURITY.md), [CONTRIBUTING.md](CONTRIBUTING.md), [ROADMAP.md](ROADMAP.md) and [LICENSE](LICENSE). MIT. No certification or affiliation claims.


## Interface preview

![Cropped preview of the locally tested application](docs/preview.webp)
