# Creative Studio — independent starter

A small, usable browser-based creative review system by Sharad Tiwari. The public demo is entirely deterministic: it models specialist concept, rendering, revision and QA stages without calling an AI provider. It draws real PNG assets using Canvas. The fictional FolioNorth brand, example messages and original artwork are not production materials.

## Run

Requires a modern browser; Node.js 20+ for the optional local server and tests.

```sh
node server.cjs
# Open http://127.0.0.1:8788/
node --test creative-engine.test.cjs
```

Alternatively host the four creative-studio HTML/CSS/JS files on any static host; open creative-studio.html. No backend, installation or API keys required for the deterministic mode.

### Try the review journey

1. Edit or use the synthetic brief; generate three concept proposals and select one.
2. Approve the concept; the engine renders square, portrait and landscape placements.
3. Inspect the intentionally oversized landscape headline. Pin feedback and choose **Fit headline to safe area**; the actual geometry is checked again. Try exact headline/CTA edits or removing the eyebrow. Each change creates a new version scoped to the selected placement.
4. Inspect the measured results and approve release only when all pass. Download the PNGs and versioned manifest (brief, concept, spec, QA, approvals and pin evidence). The release is locked. Use a fresh run for revisions.

### Optional model-assisted concept generation

The bundled loopback-only Node server supports a user-configured, chat-completions-compatible JSON endpoint. Set CREATIVE_MODEL_ENDPOINT to the full endpoint URL, CREATIVE_MODEL_ID to its model ID and CREATIVE_MODEL_KEY to your own credential in the server environment; never store keys in the repository. Start the server and open http://127.0.0.1:8788/?model=1. The only external call is to the explicitly configured endpoint, when **Generate concepts** is clicked. It sends the entered brief, so use only data you are permitted to transmit. Provider charges may apply. The server validates structured output before it enters the pipeline; outputs are not automatically retried. Provider compatibility must be tested against your chosen service. Rendering, QA and revision remain model-free. The public-hosted page never uses this endpoint.

## Engineering decisions

- Code owns the workflow and approval gates; role output has bounded fields and a strict schema.
- Versioned specs with stable placement IDs and explicit null removal avoid lost revisions.
- Canvas geometry and bounding boxes check safe areas, collisions and minimum type. Simple risky-phrase checks and visual provenance are reported. The checks are sample constraints, not official platform compliance or comprehensive claim validation.
- Feedback records include placement, prior/new version, coordinates and requested patch. Evidence is checked after rendering; sibling specs remain unchanged.
- Human release approval gates downloads and freezes the run. No ad platform SDKs, credentials, write-back or publishing.
- The JSON manifest is sufficient to recreate artwork with the same browser/font/renderer environment. Browser typography and antialiasing can differ.

## Deliberate boundaries

Static creatives only. No animated/video generation, actual paid media uploads, persistent server database, production claim registry, automated aesthetic critic or measured campaign results. Browser state is in-memory, export the manifest before resetting. The sample safe area rules are illustrative, not guarantees of ad network acceptance. Model adapter is optional; no live provider was required to run the demonstration. No employer code, assets, prompts, data or technical specifications are shipped.

## Deployment

Static mode can be hosted on GitHub Pages or any web host without secrets. Local model mode must remain trusted and loopback-only; do not expose server.cjs to the public internet. Extend the roles, placement presets, claims controls and QA fixtures before using for production. 
