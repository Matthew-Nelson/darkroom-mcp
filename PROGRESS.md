# Progress

## Current: M7 done (tagged `m7`) · Phase 2 roadmap complete

| Milestone | Status | Tag |
| --- | --- | --- |
| Spec review and stress test | done | — |
| Spike: local models on ComfyUI | done | — |
| M0: Scaffold and mock | done | `m0` |
| M1: Local generation (Z-Image) | done | `m1` |
| M2: Ledger + first paid provider | done | `m2` |
| M3: Router and guardrails | done | `m3` |
| M4: Ship it | done | `m4` |
| M5: Gemini provider | done | `m5` |
| Fix: ComfyUI cancel path (M1 review Lows) | done | — |
| M6: Accessibility metadata | done | `m6` |
| M7: Image-to-image and editing | done | `m7` |
| Chore: FLUX.2 [klein] 4B benchmark (SPEC.md) | done | — |
| Feature: session folders | done | — |
| Later: GitHub release | not scheduled | — |

Status values: `not started` → `in progress` → `awaiting review` → `done` (only once tagged).

## M0 gates

- [x] `npm run check` passes (94 tests: 88 unit, 6 stdio integration)
- [x] Done when: `claude mcp add` registers the server with `DARKROOM_PROVIDER_ORDER=mock` and Claude Code returns a placeholder image it can see
- [x] Preview payload size measured against Claude Code's MCP output limit
- [x] Matt approved (saw a placeholder image in his own session)
- [x] Tagged `m0`

## M1 gates

- [x] `npm run check` passes (125 tests: 117 unit, 8 stdio integration); `npm run test:comfyui` passes against the real server (3 tests)
- [x] Done when: a real Z-Image `final` image generated from Claude Code at zero cost, saved with its sidecar, without a client timeout
- [x] Done when: health check with the GGUF plugin removed reports a clear, actionable error
- [x] Matt approved (ran the smoke-test checklist locally: all passed)
- [x] Tagged `m1`

## M2 gates

- [x] `npm run check` passes (248 tests); real contract suite passes against OpenAI (`DARKROOM_CONTRACT_OPENAI=1`, 5 tests)
- [x] Done when: the same prompt and aspect ratio run on mock, comfyui, and openai by changing only `provider`
- [x] Done when: a paid request over the cap is refused
- [x] Matt approved PR #5 (after two multi-model reviews; all findings worth fixing were fixed)
- [x] Merged (PR #5) and tagged `m2` (the tag was moved onto the merge of the wrap-up docs PR, at Matt's request)

## M3 gates

- [x] `npm run check` passes (276 tests, after review fixes)
- [x] Done when: with ComfyUI stopped and order `comfyui,openai`, requests fail clearly by default (unhealthy skip doesn't reach the paid provider)
- [x] Done when: they fall back to the paid provider only with `DARKROOM_ALLOW_PAID_FALLBACK=true`
- [x] Done when: a generic `OPENAI_API_KEY` alone enables nothing
- [x] Matt approved and merged PR #7 (after a multi-model review; all 4 Low findings fixed)
- [x] Tagged `m3`

## M4 gates

- [x] `npm run check` passes (293 tests, after review fixes)
- [x] Done when (adapted, see Deviations): a clean install from the packed tarball with one `claude mcp add ... -e DARKROOM_PROVIDER_ORDER=mock -- npx ...` command generates a mock image in under five minutes (19 s)
- [x] Eval run and report committed (20 of 20 images, $0.10)
- [x] ~~Demo GIF~~ skipped for v1 (Matt, Oct 3, 2026), then dropped (Oct 4; see Deviations)
- [x] Matt approved and merged PR #8 (after a multi-model review; all 11 findings fixed)
- [x] Tagged `m4`

## M5 gates

Done when (agreed with Matt, Oct 3, 2026):

- [x] `npm run check` passes (354 tests, after review fixes); real contract suite passes against Gemini (`DARKROOM_CONTRACT_GEMINI=1`, 5 tests)
- [x] Same prompt and aspect ratio on mock, comfyui, openai, and gemini by changing only `provider`
- [x] A bad key gives a clear error, $0 charged, and the key appears nowhere in the output
- [x] With order `comfyui,gemini` and ComfyUI stopped: refused by default, falls back to Gemini only with `DARKROOM_ALLOW_PAID_FALLBACK=true`
- [x] A Gemini request over the cap is refused
- [x] Cost benchmark and eval recorded; costs compared with list price and OpenAI; estimates calibrated
- [x] Matt approved and merged PR #10 (after a multi-model review; all 5 findings fixed)
- [x] Tagged `m5`

## Session folders gates

Asked for by Matt on Nov 6, 2026: images got lost in one flat folder. He chose a folder per session named by date, project, and session (option C of four).

- [x] `npm run check` passes (539 tests, after the review fixes)
- [x] Done when: an image generated through the server, started the way Claude Code starts it, lands in that session's folder. Run against the built `dist/` over stdio with this session's `CLAUDE_PROJECT_DIR` and `CLAUDE_CODE_SESSION_ID` on real ComfyUI (draft): 5 images, 91–99 s each, all in `~/.darkroom/images/2026-11-06_darkroom-mcp_a1a9e5c8/`. `list_images` listed all 5 alongside the old flat images (53 in total); `save_alt_text` and `check_contrast` found a new image by filename alone, and `check_contrast` still found an image saved flat before the change.
- [x] Adversarial review (one agent): 1 Medium, 1 Low, and 1 Nit fixed with failing tests first; one naming nit left to Matt (the branch prefix)
- [ ] Not verified: whether `/clear` gives a new session id without restarting MCP servers. If it does, images after `/clear` keep going into the folder of the session the server started in.
- [x] Matt approved and merged PR #27

## M7 gates

- [x] `npm run check` passes (516 tests, after the review fixes); real contract runs pass with a reference: ComfyUI (`DARKROOM_CONTRACT_COMFYUI=1`, 6 tests), OpenAI and Gemini (the reference case only, 2 tests)
- [x] Done when: the same reference image and prompt run on every provider that supports it by changing only `provider` (mock, comfyui, openai, gemini)
- [x] Done when: a provider without support refuses clearly (a ComfyUI template with no image-to-image companion, named explicitly)
- [x] Paid benchmark within the agreed $0.75: about $0.33 spent
- [x] Matt approved and merged PR #18 (after a multi-model review; all 6 findings fixed)
- [x] Tagged `m7`

## M6 gates

Done when (agreed with Matt, Oct 4, 2026; decisions in SPEC.md under "Phase 2 roadmap"):

- [x] `npm run check` passes (445 tests, after review fixes)
- [x] Claude generates an image, writes its alt text, and `list_images` shows it
- [x] The contrast check gives the right ratios for known color pairs, and a sensible verdict for a real image
- [x] Matt approved and merged PR #17 (after a multi-model review; all 6 findings and 3 follow-up nits fixed)
- [x] Tagged `m6`

## Next up

Roadmap in SPEC.md under "Phase 2 roadmap". In order, each starting with a short plan for Matt:

The Phase 2 roadmap is done. What's left, none of it scheduled:

1. **Later:** a GitHub release.
2. **Proposed, not decided:** more aspect ratios (4:3, 3:4, maybe 4:5 and 5:4; Gemini supports them natively and OpenAI takes almost any size) and, locally, rendering at a reference's exact shape when no `aspect_ratio` is given, so the image-to-image template doesn't crop it. Raised by Matt on Oct 4, 2026, after seeing local results come back reframed. A spec change, so it needs Matt's go-ahead.

## Deviations from spec

- **Images go into a folder per session** (Matt, Nov 6, 2026, after M7). SPEC had every image directly in `DARKROOM_OUTPUT_DIR`. Now a Claude Code session saves into `<local start date>_<project>_<first 8 of session id>`, read from `CLAUDE_PROJECT_DIR` and `CLAUDE_CODE_SESSION_ID`; without them, a folder per local date. Those variables were observed on the running server, not found documented, so a missing or odd value falls back to date folders instead of failing startup. Images saved flat before the change are still found and listed. The eval keeps the flat layout. SPEC.md and the README updated.

- **`reference_strength` added to `generate_image`** (Matt, Oct 4, 2026, during M7). SPEC planned only `reference_image`. Local image-to-image needs a dial: at a fixed denoise of 0.5 a flat logo came back nearly unchanged (it needed about 0.7), while a photo already rearranges at 0.65. It's 0.1–1, default 0.5, mapped to ComfyUI's denoise through the template mapping; paid providers ignore it with a note in `ignored_params`.
- **A reference's aspect ratio becomes the default** (Matt, Oct 4, 2026, M7). With a `reference_image` and no `aspect_ratio`, the output takes the reference's closest supported shape instead of 1:1. The sidecar's `request.aspect_ratio` records the ratio actually used.

- **Additions to `save_alt_text`** (M6). It also records `alt_text_updated_at` and returns `previous_alt_text`, so replacing alt text can be undone; that's also why it's annotated `destructiveHint: true`. Alt text is capped at 1,000 characters.
- **The contrast verdict counts failing colors together** (Matt, Oct 4, 2026, after the M6 benchmark). Agreed at the start: pass only against every color covering at least 10%. The benchmark showed clustering can split one failing area (pines, 13% of a band) into colors under 10% each, which then didn't count. Now a text color fails when the colors it fails against cover 10% or more together; `worst_ratio` is the ratio where the lowest-contrast colors reach 10%.
- **How dominant colors are found** (M6). SPEC said only "from sharp". The image (or region) is shrunk to 256px, bucketed at 5 bits per channel, grouped with weighted k-means (at most 6, seeded deterministically), and groups within 40 RGB units merged.

- **Gemini became M5, in several commits** (Oct 3, 2026). SPEC planned it as one self-contained commit. The provider is still one new file plus one registry line, but it came with a shared-helpers refactor (`src/providers/paid-api.ts`), two config variables (`DARKROOM_GEMINI_MODEL`, `DARKROOM_GEMINI_TIMEOUT_MS`), and benchmark calibration as separate commits. SPEC.md updated.
- **Gemini is the pricier paid provider** (M5). A Gemini `draft` ($0.046) costs more than an OpenAI square `final` ($0.0133); a Gemini `final` ($0.0685) costs about 5× as much. It's documented as the second paid option, not a cheaper one.
- **Gemini supports `seed`, approximately** (M5). The benchmark showed the same seed keeps the composition (slightly reframed) and carries from a 512px draft to a 1K final, so `supports.seed` is true. Its seed is a 32-bit signed integer; larger seeds are refused before sending, uncharged.
- **`generateContent`, not the Interactions API** (M5). Google now steers new projects to the beta Interactions API, but recommends `generateContent` for stable deployments, and Interactions stores requests by default.
- **Gemini's unlabeled output tokens are billed at the text rate** (M5). Each response reported 414–482 output tokens beyond the `IMAGE` count, with no modality and no `thoughtsTokenCount`. Darkroom prices them at the $3/M text and thinking rate, which puts its computed costs 2.2–2.6% over the per-image list price (that price covers only image tokens); at the image rate they'd be 37–59% over. Confirmed by Google's billing report (Matt, Oct 4, 2026): $1.214 billed for Oct 3 (UTC), against Darkroom's $1.215.

- **Public repo, no npm package** (Matt, Oct 3, 2026). Darkroom is a portfolio piece: the repo goes public and is never published to npm. `package.json` has `"private": true` so `npm publish` refuses (`npm pack` still works), the dead `prepublishOnly` hook is gone (`prepack` now runs the build, so a fresh clone's tarball includes `dist/`), and SPEC's "published package" goal and Phase 2 gate now mean the public repo. Before going public, all 106 commits, PR text, and review comments were searched for keys: only test fakes. Commit author emails stay as they are (rewriting history would break the tags and PR merges).
- **Roadmap trimmed** (Matt, Oct 4, 2026). Dropped: the demo GIF, the Flux schnell and SDXL templates, prompt presets, and remote deployment on AWS. Phase 2 is now M6 (accessibility metadata) then M7 (image-to-image), after the cancel-path fix. The spike's records (model table, `scripts/bench-comfyui.py`, fixtures naming Flux files) stay as history.
- **No demo GIF in v1** (Matt, Oct 3, 2026). SPEC's M4 lists a README GIF of Claude generating, critiquing, and regenerating. Skipped, then dropped on Oct 4; the README's visuals are the eval thumbnails.
- **No npm publish in M4** (Matt, Oct 3, 2026: the repo stays private, and publishing is undecided; superseded after M5 by "Public repo, no npm package" above). The acceptance test ran against the packed tarball instead (`npm pack`, then `claude mcp add ... -- npx -y -p <tgz> darkroom-mcp` with an empty npm cache), which exercises the same install path. License: MIT.
- **The eval budget is per UTC day** (M4). The eval keeps its own ledger in `DARKROOM_EVAL_OUTPUT_DIR` (default `~/.darkroom/eval`, apart from the images `list_images` shows), using the same daily-keyed ledger code with `DARKROOM_EVAL_BUDGET_USD` (default $0.50) as the cap. A run that would spend anything stops after printing its estimate unless given `--yes`. The cache key also includes aspect ratio and quality.
- **`tsx` is a new devDependency** (M4), to run `eval/run.ts` straight from the TypeScript sources with the real router. No new runtime dependency.
- **Only healthy results are cached for 60s** (M3). SPEC says "health check cached for 60s". Caching a failure would leave ComfyUI skipped for up to a minute after it's started; checks are cheap, so unhealthy providers are rechecked on every call. A failed `generate` also drops the provider's cached result.
- **Which failures fall back** (M3): anything except a `ContentRefusedError`, the caller's own cancel, or a failure of an explicitly chosen provider (which is returned as is). Each failure is listed in `skipped_providers` as `failed: <reason>`.
- **One PR per milestone** (decided Oct 2, 2026, start of M3). Replaces one PR per slice; the slices are now single-idea commits inside the milestone's PR. `CLAUDE.md` and SPEC.md updated.
- **Additions to the `list_*` tools** (M3). `list_providers` also lists providers that aren't enabled or built yet (with how to enable them), gives estimates for a square `draft` and `final`, and notes when a paid provider behind a free one is only used by name. `list_images` also returns the sidecar path, model, quality, aspect ratio, size, and seed (so a draft can be rendered as final later), plus `total` and `unreadable` counts. `ImageProvider` gained a `model` field so `list_providers` can name models before anything is generated.
- **The first paid provider is OpenAI, and it is now the cheaper one** (decided Oct 2, 2026, start of M2). Checked today: `gpt-image-2.5-flare` bills $30/M image output tokens, roughly $0.006 (low) to $0.05 (high) per 1024² image, and accepts any size in multiples of 16. Gemini 3.1 Flash Image is $0.045–$0.067 per image, and its Lite variant is $0.034 at 1K only. The spec called Gemini "cheapest"; SPEC.md's provider table was updated in PR #5 after review.
- **OpenAI `draft` isn't 0.25MP** (M2). OpenAI's minimum image is 655,360 pixels, so `draft` renders at the smallest allowed size (816×816 at 1:1) at `low` quality; `final` uses the shared 1MP sizes at `medium` (Matt chose `medium` over `high` after the benchmark: `high` cost ~10× `low` for little visible gain). The spec allows per-provider tier mappings; this one is documented in the README, SPEC, and the tool's `quality` description.
- **Paid-provider rates live in code, not env vars** (M2). SPEC said prices "live in config". The model is configurable (`DARKROOM_OPENAI_MODEL`), but per-token rates are a one-line-per-model table at the top of `openai.ts`, and an unknown model fails startup. Env vars for rates would let a typo silently under-reserve against the cap. SPEC.md updated.
- **`config.ts` lists which providers are paid** (`PAID_PROVIDERS`), so the paid gate knows a not-yet-built `gemini` is paid. The contract suite checks every built provider's `isPaid` against it.
- **The paid gate for skipped free providers lands in M2, not M3.** Once a paid provider can run, the stub router's unhealthy-skip would otherwise reach it. Fallback on failure stays in M3.
- **`ImageProvider.generate` takes an optional third argument, `onProgress`** (M1). Providers report state changes ("Queued in ComfyUI", "Sampling step 3/8"); the tool turns them into MCP progress notifications with a 5s heartbeat. `progress` is elapsed seconds, since MCP requires it to increase and no provider knows the total time.
- **Provider factories can be async, and a missing `COMFYUI_WORKFLOW` template fails startup** (M1), matching "fail fast" for config.
- **The ComfyUI template's output node is `PreviewImage`** (ComfyUI's temp folder), not `SaveImage`, so `DARKROOM_OUTPUT_DIR` holds the only permanent copy.
- **The mapping file's model filenames are written into the graph at request time**, so the map is the source of truth; a test keeps the template's copies in sync so it still loads in ComfyUI as-is.
- **Cancellation is targeted:** dequeue our job (`POST /queue {delete}`), then `POST /interrupt {prompt_id}` only if `/queue` shows our job running. A bare `/interrupt` would stop another client's job.
- **`quality` tiers are a pixel budget, not a short edge** (agreed Oct 2, 2026, start of M1). `draft` ≈ 0.25MP, `final` ≈ 1MP, sides rounded to multiples of 16. The short-edge rule made a 16:9 `final` 1824×1024 (1.8× the pixels of a square one), slower and a memory risk on 16GB; diffusion models are trained near 1MP. Mock uses the same sizing. SPEC.md updated.
- **Node 22+ instead of Node 20+** (decided Oct 2, 2026, after M0). Node 20 reached end-of-life in April 2026. `engines` is `>=22.12.0` (vitest 5's floor), CI tests Node 22 and 24, and vitest is 5.x. TypeScript stays on 6.0 because typescript-eslint doesn't support 7 yet. Updated Oct 30, 2026: CI also tests Node 26 (LTS since Oct 28), and `.nvmrc` pins development to Node 24 so local installs use npm 11, as Dependabot does. Updated Dec 16, 2026: `.nvmrc` moves to Node 26, which also bundles npm 11; `engines` and the CI matrix are unchanged.
- **Additions to `generate_image` output:** `sidecar_path`, and `cost_is_estimate` (true when the provider didn't report an actual cost), so "actual vs. estimate" isn't ambiguous. Free providers (`mock`, `comfyui`) report an actual $0, so `cost_is_estimate` is false for them (decided Oct 2, 2026, M1 review).
- **`DARKROOM_OUTPUT_DIR` expands a leading `~/`.** Values in `~/.claude.json` aren't shell-expanded, and `~/...` is absolute in intent. Other relative paths are still rejected.
- **M0 router is a stub:** explicit provider, or the first implemented and healthy one in the order; no fallback on failure, no health caching. Provider names not built yet (comfyui until M1) are skipped with "not available in this version of Darkroom yet", so the default order gives a clear error rather than a startup crash. It also refuses every paid provider until the ledger lands in M2.

## Open questions

- ~~Which paid provider ships in v1?~~ Resolved at the start of M2: OpenAI.
- ~~Does Claude Code reset its MCP tool timeout on progress notifications?~~ Resolved in M1: yes for the idle timeout (30 min for stdio), and the wall-clock default is ~28h. Claude Code sends a `progressToken` on every `tools/call`. Details in SPEC.md under "Timeouts and progress".
- ~~License~~ Resolved at the start of M4: MIT.

## Log

### Oct 5, 2026 (UTC) — M7 done (tagged `m7`)

Matt approved PR #18 after the review fixes. Spend for M7: about $0.33 of the agreed $0.75 ($0.277 through the benchmark ledger, about $0.06 for the real contract run).

### Oct 5, 2026 (UTC) — review of PR #18

Multi-model review of `095a3c1` (`reviews/pr18-095a3c1.md`; opus, sonnet, and gemini-3.1-pro-high legs): 17 raised → 11 verified → 6 survived, all Low. All six fixed on the branch, each code fix test-first (every new test failed against `095a3c1` first):

- **A3:** refusing a named provider that can't take a reference said to leave out provider, which dead-ends with order `comfyui,openai` and paid fallback off (comfyui is skipped, then the paid gate stops openai). The hint now says to name a capable provider, and offers the configured order only when a capable one is reachable.
- **A2:** `COMFYUI_WORKFLOW=zimage-img2img` loaded, then sent the placeholder `example.png` with every text-only request. A template whose mapping has a `referenceImage` input is now refused as the main one.
- **A1:** the provider reports one model and one `supports.negativePrompt` for both templates; loading now requires the companion to match on both.
- **A5:** a 6000×150 image passed the 64px minimum, then came out of the 2048px scale-down at 2048×51. The scaled size is checked too.
- **A6:** with a reference, a moderation refusal blamed only the prompt. It now says the prompt or the reference image may have been refused.
- **A7:** SPEC's comfyui, openai, and mock rows and the `generate_image` and `list_providers` returns now describe M7.

`npm run check`: 516 tests. No spend.

### Oct 5, 2026 (UTC) — M7 benchmarked and accepted; awaiting review

**Paid benchmark** (`~/.darkroom/benchmark-m7/`, through the real router and ledger, cap $0.40, each response's usage recorded). Reference: the M2 fox café image (1248×832, made by OpenAI); prompt: the same scene at night, keeping the fox, the headline, the cup, and the croissant. A second reference, the M1 red bicycle final (1024×1024), turned to deep winter.

| Request | Reference | Output | Time | Input tokens (image) | Output tokens | Actual | Estimate then |
| --- | --- | --- | --- | --- | --- | --- | --- |
| openai draft 3:2 | 1248×832 | 992×672 | 10.3 s | 1,077 (1,014) | 118 | $0.011967 | $0.046905 |
| openai final 3:2 | 1248×832 | 1248×832 | 12.2 s | 1,077 (1,014) | 292 | $0.017187 | $0.061455 |
| openai draft 1:1 | 1024×1024 | 816×816 | 10.2 s | 1,066 (1,024) | 171 | $0.013532 | $0.046740 |
| openai draft 3:2 | 2048×1365 | 992×672 | 13.5 s | 1,520 (1,457) | 118 | $0.015511 | $0.046905 |
| gemini draft 3:2 | 1248×832 | 624×416 | 8.4 s | 305 (258) | 1,103 (747 image) | $0.046041 | $0.047416 |
| gemini final 3:2 | 1248×832 | 1264×848 | 10.1 s | 305 (258) | 1,479 (1,120 image) | $0.068430 | $0.069796 |
| gemini draft 1:1 | 1024×1024 | 512×512 | 11.1 s | 285 (258) | 1,079 (747 image) | $0.045959 | $0.047399 |

Findings:

- OpenAI's reference tokens grow with its size (1,014 at 1248×832, 1,024 at 1024×1024, 1,457 at 2048×1365), far under the 5,000 guessed. The estimate is now 800 + 300 per megapixel, 10–12% above each measurement. Output tokens match plain generations (118 for a 3:2 draft, 171 square), so an edit costs about $0.008 more than a generation at 1MP.
- Gemini counts a reference as 258 tokens at both sizes (~$0.0001), so its prices don't change. Estimate dropped from 1,500 to 400 tokens.
- Both followed the edit closely. OpenAI kept the scene almost pixel for pixel, changing only the light; Gemini's 3:2 draft mirrored the layout left to right, and its final didn't.

**Contract, real.** `DARKROOM_CONTRACT_COMFYUI=1`: 6 passed in 4m18s (a plain draft and a reference draft). `DARKROOM_CONTRACT_OPENAI=1 DARKROOM_CONTRACT_GEMINI=1 … -t "reference image"`: both passed (about $0.06, outside the ledger by design).

**Acceptance**, over stdio against this branch's `dist/`, order `comfyui,mock,openai,gemini`, the fox reference and night prompt, no `aspect_ratio` (so all took the reference's 3:2), changing only `provider`:

| Provider | Size | Time | Cost | Result |
| --- | --- | --- | --- | --- |
| mock | 624×416 | <1 s | $0 | The reference under the placeholder text |
| comfyui | 624×416 | 136 s | $0 | Layout kept, rain on the window, but the room still bright and the headline garbled ("DARK ROOM DAILY") at the default strength |
| openai | 992×672 | 13 s | $0.011967 | Night scene, everything else kept |
| gemini | 624×416 | 9 s | $0.046092 | Night scene, everything else kept |

Then a refusal: a temporary text-only copy of the template (`COMFYUI_WORKFLOW=zimage-noref`, not committed) with order `comfyui,mock`. `list_providers` gave comfyui `reference_image: false`. Named explicitly, it was refused: "Provider "comfyui" can't use a reference image. Enabled providers that can: mock. Leave out provider to use the configured order, or drop reference_image." Without `provider`, comfyui was skipped ("can't use a reference image") and mock served it.

Spend for M7: $0.276686 in the benchmark ledger plus about $0.06 for the contract run: about $0.33 of the $0.75 agreed.

### Oct 4, 2026 (UTC) — M7 started: reference images (branch `m7/reference-image`)

Matt picked, at the start: any local image as a reference (not only Darkroom's), skip in the provider order and refuse when named, the reference's shape as the default aspect ratio, and a paid budget of $0.75.

Built so far, each commit passing `npm run check`: reference loading (decode, turn upright, strip metadata, cap at 2048px; refused before any network call if it isn't a PNG, JPEG, or WebP); `supports.referenceImage` and the router's skip/refuse rule, with `list_providers` showing it; `reference_image` on `generate_image`, with mock drawing the reference; Gemini (inline part) and OpenAI (`/v1/images/edits`, multipart via the built-in FormData); ComfyUI (upload to `input/darkroom/`, a `zimage-img2img` companion template); and `reference_strength`. 505 tests.

Docs checked: OpenAI's image guide (edits take `image`/`image[]` as multipart, PNG/JPEG/WebP under 50MB; gpt-image-2 always reads inputs at high fidelity), Gemini's image generation and understanding pages (inline images in `parts`, 20MB request limit, PNG/JPEG/WebP/HEIC/HEIF), and ComfyUI's `/upload/image` and `LoadImage`, `ImageScale`, `VAEEncode` against the local 0.38.0 server.

**Denoise, measured locally** (Z-Image Turbo, 3:2 draft 624×416, ~100 s each, seed 20261004). Reference: the M2 fox café image (made by OpenAI); prompt: the same scene at night with rain on the window.

| Denoise | Result |
| --- | --- |
| 0.5 | Layout kept (cup, fox, window, headline); rain and dusk outside, the room still fairly bright |
| 0.65 | A real night scene, but rearranged: the fox lower, the croissant gone |
| 0.8 | A new picture; little of the reference's composition left |

0.5 went into the template. Matt then ran five logo restyles (a flat "California Burrito" logo, from another session): at 0.5 the synthwave try came back nearly identical to the logo; at 0.7 synthwave, citrus-crate label, embroidered patch, stained glass, and tattoo flash all came through in the logo, with the lettering spelled right in all five, but none of the asked-for backgrounds (navy fabric, orange groves, parchment) appeared over the logo's white field. That led to `reference_strength` (see Deviations). $0 so far.

Along the way: local `main` was behind `origin/main` (PR #16's merge hadn't been pulled), which showed up as the two cancel-test flakes PR #16 had fixed. Pulled and rebased the unpushed branch.

### Oct 4, 2026 (UTC) — M6 done (tagged `m6`)

Matt approved, and PR #17 was merged (merge commit) after the review fixes. Spend for M6: $0 (mock, plus one local Z-Image render for the benchmark).

### Oct 4, 2026 (UTC) — review of PR #17

Multi-model review of `2ead1d9` (`reviews/pr17-2ead1d9.md`): 12 raised → 6 survived, all Low. All six fixed, each code fix test-first (every new test failed against `2ead1d9` for the reason given):

- **C6:** `find()` didn't run `checkRoot()`, so a bare filename followed an output folder swapped for a symlink (an absolute path was refused). It now runs the same guard as `save()`.
- **C5:** `find()` passed raw ENOTDIR/EACCES messages through. ENOTDIR now says "No image at …", and any other resolve failure is a `StorageError`. The review's example (`/etc/hosts/foo.png`) doesn't actually hit ENOTDIR, since `find()` resolves the folder part, so the test runs a path one level through a file.
- **C1:** a sidecar write that failed partway left its `.tmp` file behind; the write is now inside the try that unlinks it. Tested with a mocked `writeFile` that creates the file, then fails with ENOSPC (`test/unit/storage-faults.test.ts`).
- **C4:** `list_images` listed any `<anything>-<8 hex>.json`, so it could show paths `find()` refuses. Both now share `SIDECAR_NAME` from `storage.ts`. Every image in `~/.darkroom/images` matches.
- **C3, C2:** the PR body still stated the old verdict rule and 438 tests; both updated (444 tests now).
- **Follow-up nits** from re-checking the fixes: with C6, `find()` ran `checkRoot()`, which recreates a deleted output folder and refused with "refusing to write", odd for the read-only `check_contrast`. A lookup now reports the folder missing instead of creating it, and the message says "refusing to use it" (both test-first). Also dropped a stray blank line in `list-images.ts`. 445 tests.

### Oct 4, 2026 (UTC) — M6 benchmark on a real Z-Image (asked for by Matt)

`~/.darkroom/images/m6-benchmark-lake-hero-5cce5183.png`: ComfyUI, Z-Image Turbo, 16:9 `final` (1360×768), seed 20261004, 4m08s, $0, generated through this branch's build. The prompt asked for a misty mountain lake at sunrise, pines on the far shore, a red canoe on a pebble shore in the lower right, and a pastel sky in the upper third with room for a headline. Everything asked for is there; pines on the right also rise into the top-right corner, so the open sky is the left two-thirds.

Alt text, written after looking at it and saved with `save_alt_text` (138 characters; `list_images` returns it): "A red canoe rests on a pebble shore beside a still, misty mountain lake at sunrise, with pine forest and a mountain under a pale peach sky."

`check_contrast` with `#ffffff`, `#111111`, `#1f2a44`, checked against an independent per-pixel count (Pillow; the share of pixels where each color misses 4.5:1):

| Region | White | `#111111` | `#1f2a44` | Per pixel, fails body text on |
| --- | --- | --- | --- | --- |
| Whole image | fail (1.51:1) | fail (1.22:1) | fail (1.08:1) | 47% / 54% / 57% |
| Top-left sky `{0.03, 0.04, 0.6, 0.22}` | fail (1.54:1) | pass (12.19:1) | pass (9.2:1) | 100% / 0% / 0% |
| Full-width top third | fail (1.5:1) | **pass (8.29:1)** | **pass (6.26:1)** | 87% / **13%** / **13%** |
| Lower-left water | fail (1.88:1) | fail (1.35:1) | fail (1.02:1) | 55% / 46% / 52% |

11 of 12 verdicts agree. **Gap found:** in the full-width top third, dark text passes, but it fails on 13% of the band (the top-right pines). The pines came back as two dark colors, 8% and 5%; each is under the 10% cutoff, so neither counted. The rule as built lets one failing area escape when clustering splits it. Matt chose to fail when the colors a text color fails against *together* cover 10% or more (rather than counting pixels). Fixed with a failing test first; rerun, all 12 verdicts now match the per-pixel count (dark text in the full-width top third fails at 2.79:1 against the pines, body and large).

### Oct 4, 2026 (UTC) — M6 built and accepted; awaiting review

Branch `m6/accessibility`. Matt chose, at the start: `check_contrast` as its own tool, images found by absolute path or filename, and a verdict judged against the worst color covering ≥10% of the area, with an optional region.

Commits: find a saved image and rewrite its sidecar atomically (storage); `save_alt_text` and `alt_text` in `list_images`; WCAG 2.2 contrast math; dominant colors with sharp; `check_contrast`; README and SPEC.

Acceptance:

- **Alt text, end to end.** Headless `claude -p` (Claude Code 2.1.289) against this branch's `dist/`, `DARKROOM_PROVIDER_ORDER=mock`, a scratch output folder. Asked to generate a hero image of a mug, write and save its alt text, then report what `list_images` returned. Claude called `generate_image`, looked at the preview, saw it was a mock placeholder, and saved alt text describing what's actually there ("Placeholder graphic: a navy panel with white text describing a planned photo of a ceramic mug…") rather than the mug it asked for. `list_images` returned that text exactly; the sidecar on disk has `alt_text` and `alt_text_updated_at`. Cost $0 (mock).
- **Known pairs.** Unit tests, cross-checked against an independent Python implementation: black/white 21:1, `#767676` 4.54 (passes body text), `#777777` 4.47 (fails), `#949494` 3.03 (passes large text), `#959595` 2.99 (fails), and others.
- **A real image.** `check_contrast` over stdio on a Z-Image `final` (1248×832, a white mug by a window), text colors `#ffffff` and `#111111`:
  - Whole image: both fail (worst 1.32:1 and 1.73:1). Six colors from near-white to dark wood; nothing reads on all of it.
  - Window, top-left: one color `#d9e1d6`; dark text passes (14.1:1), white fails (1.33:1).
  - Wall, top-right: `#504740` 99%; white passes (9.06:1), dark text fails (2.08:1).
  - Desk, bottom strip: white fails (1.23:1, against sun-washed `#ebe7e2`, 38%); dark text fails body (4.22:1, against `#95704c`) but passes large.
  - The wall and the desk strip looked wrong to me at first: the wall looks light grey next to the window, and the strip looks like all wood. Sampling pixels showed the tool was right: Pillow (in ComfyUI's venv) gives the wall a mean of `(81,72,65)` and the window `(217,225,214)`, matching the tool, and the left third of the strip is near-white `(235,232,228)`. The README now uses this as its example of why to measure rather than eyeball.
- Inspector CLI (2.9.0) lists all five tools.

Along the way: one `npm run check` failed on a timing-dependent ComfyUI cancel test from PR #15 (it passed alone and on rerun). It's fixed separately in PR #16 (`fix/comfyui-test-timing`, test-only). Commit `93d3901` (contrast math) went in during that failing run; its own tests passed, and the full suite passed on the next run. Mid-session, a stray `inspector --version` opened the Inspector web UI on Matt's machine; closed straight away.

### Oct 4, 2026 (UTC) — review of PR #15 (cancel path)

A triple review (opus and sonnet legs; the third leg was skipped) raised 12 findings: 7 survived verification, all Low, and all 7 were fixed. The fixes:

- The timeout and abort flags are now read before the cancel runs, so a polling 500 is no longer reported as a timeout.
- If a timeout or abort hits after ComfyUI finished, while Darkroom fetches the image, the message says the job finished and the image wasn't fetched or saved.
- A job still pending after the delete gets a second delete. If it's still there after that, the cancel counts as failed.
- After `/interrupt`, the cancel checks `/history`, so a job that ended on its own first isn't reported as stopped.
- No cancel runs after a submit that failed outright, since nothing was queued.
- Other errors now say what the cancel did, too.
- Two stale comments were fixed.

Testing:

- Wrote 10 failing tests first: 8 new ones, plus 2 where the expected message changed. `npm run check`: 365 tests.
- `npm run test:comfyui`: 3 passed, and the mid-sampling abort was still interrupted. ComfyUI's log showed "Interrupting prompt …" and "Processing interrupted".
- Spend: $0.

Re-check of `bfb2a7e`: all 7 fixed, 1 new Low (N1). Once the interrupt or delete had gone through, the follow-up `/history` reads that refine the message could still fail, and that turned a working cancel into "couldn't cancel… may still be running", with the 500 text twice. Those reads are now best effort. 2 new tests, written first and failing; `npm run check`: 367 tests.

Two leftovers from that re-check, both done: the `cancel()` doc comment now says the `/history` checks are best effort, and a new test covers a `/history` entry that already holds `execution_interrupted` (it fails if that check is removed). `npm run check`: 368 tests. Matt approved the merge.

### Oct 4, 2026 (UTC) — ComfyUI cancel path fixed; awaiting review

The M1 review's Low findings, rebuilt from the code: cancel and timeout errors were written before the cancel ran, so they always said the job "was cancelled" or "was stopped". That was wrong when ComfyUI couldn't be reached, when the cancel timed out, when it got an HTTP error (which counted as success), or when the job had already ended (including a cancel after ComfyUI finished, while Darkroom was fetching the image). The cancel now runs first and reports what it did (interrupted, dequeued before it started, already ended, or failed with the reason), and the message says that. A failed cancel says the job may still be running.

Tests: 6 new unit tests (unreachable, HTTP 500, no answer, ended during the cancel, cancelled after ComfyUI finished, dequeued), written first and failing, plus 2 updated messages. `npm run check`: 359 tests. `npm run test:comfyui` against ComfyUI 0.38.0: 3 passed (draft 101s); the mid-sampling abort gave "Generation was cancelled. ComfyUI is stopping the job." and ComfyUI's log showed "Interrupting prompt …" and "Processing interrupted". Spend: $0.

### Oct 4, 2026 (UTC) — Gemini billing confirmed

Google's billing report shows $1.214 for Oct 3 (UTC). Darkroom's ledger for the same calls (contract run, benchmark, seed tests, acceptance, eval) adds up to $1.215, 0.1% over. Pricing the unlabeled output tokens at the image rate would have put it at roughly $1.6–1.8, so the text-rate reading is right and Darkroom's per-call costs match what Google bills. No code change: the estimate and actual-cost math stay as they are.

### Oct 4, 2026 (UTC) — repo made public

Matt approved; PR #11 merged (`9ec5dd7`) and tagged `v0.1.0`. Then:

- Repo visibility set to public; topics added (`mcp`, `model-context-protocol`, `claude-code`, `image-generation`, `comfyui`, `typescript`).
- Branch protection on `main`: a PR and passing CI (`check (22)`, `check (24)`) required, no approvals required (solo repo), applies to admins too, no force-pushes or deletion.
- Turned on private vulnerability reporting (`SECURITY.md` links to it), Dependabot alerts (security updates came on with them), and secret scanning with push protection.
- Secret scanning's first pass raised 2 "Google API Key" alerts, both fake keys in unit tests (`test/unit/gemini.test.ts:10`, `test/unit/paid-api.test.ts:12`); resolved as "used in tests". Push protection may block a future commit that adds a realistic-looking fake key; make fakes obviously fake (like `AIza-test-not-a-real-key`). Dependabot: 0 alerts.

### Oct 4, 2026 (UTC) — review of PR #11 (go public)

A multi-model review of `09c0f2f` (opus and sonnet legs; the Gemini leg was skipped) posted 5 findings: 1 High, 1 Medium, 3 Low. All fixed on the branch:

- **C4 (High):** `npm pack` doesn't build, and `dist/` is gitignored, so a fresh clone packed a 5-file tarball with no `dist/index.js`. Reproduced from a fresh clone first; `prepack` now runs the build, and the same clone packs 43 files, installs, and its bin lists the three tools over stdio.
- **C5 (Medium):** `SECURITY.md`'s only channel, private vulnerability reporting, is off until it's turned on after the flip. It now says to open an issue asking for a private contact, with no details, if the link doesn't work.
- **C1, C2, C3 (Low):** the old "No npm publish in M4" deviation is marked superseded and no longer gives publish steps; SPEC's M4 line says packed-tarball install; the README says the tarball is built from a clone.

`npm run check` passes (354 tests).

### Oct 3, 2026 (UTC) — M5 done (tagged `m5`)

Matt approved and PR #10 was merged (merge commit) after the review fixes. Spend for M5: about $1.22 on Gemini plus $0.0037 on OpenAI, within the agreed $1.50.

### Oct 3, 2026 (UTC) — review of PR #10

A multi-model review of `853ac2b` (opus and sonnet legs; the Gemini leg was skipped) posted 5 findings, all Low. All fixed on the branch, with a failing test first where code changed:

- **A1:** `costFromUsage`'s comment said unaccounted output is billed at the image rate, but with a breakdown present the code priced it at the text rate (the intended, logged choice). Comment fixed; a breakdown with no `IMAGE` entry is now priced entirely at the image rate, like a missing one.
- **A2:** "within 1% of list price" was wrong: Darkroom's computed costs are 2.2–2.6% over the per-image list price across the seven benchmark calls (the list price covers only image tokens), and they're Darkroom's own arithmetic, not billed amounts. The image-rate alternative is 37–59% over, not ~55%. Corrected in the code comment, README, fixtures README, and this file.
- **A4:** every 429 told the user to turn on billing; it now says to wait, retry, or check quotas, with billing as one possible cause.
- **A5:** SPEC's "checked on Oct 2" now notes Gemini's prices were checked again on Oct 3.
- **B1:** the no-image error truncated the model's text before redacting it, so a key straddling the cut could leave a fragment; it now redacts first.

`npm run check` passes (354 tests).

### Oct 3, 2026 (UTC) — M5 started: Gemini provider (branch `m5/gemini`)

Matt approved the plan: Gemini as M5, default model `gemini-3.1-flash-image`, spend budget $1.50. The key comes later.

Docs checked today: Gemini pricing (unchanged from the spec: $0.50/M input, $60/M image output, $3/M text and thinking output; 747 tokens at 512px, 1,120 at 1K; no free tier), the image generation guide, and the `generateContent` API reference (`imageConfig.aspectRatio` and `imageSize` of `512`/`1K`, `responseModalities`, `usageMetadata` with per-modality counts and `thoughtsTokenCount`, `promptFeedback.blockReason`, image `finishReason`s, `thought` parts). Google now points new projects at the beta Interactions API; Darkroom uses `generateContent`, which Google recommends for stable deployments and which doesn't store requests.

Built so far (offline): shared paid-API helpers, `DARKROOM_GEMINI_MODEL` and `DARKROOM_GEMINI_TIMEOUT_MS`, the `gemini` provider with unit tests and the offline contract suite, and `DARKROOM_CONTRACT_GEMINI=1`. Smoke test over stdio with order `gemini,mock` and only a generic `GEMINI_API_KEY` set: `list_providers` reports Gemini unhealthy with the "not set" detail, and a request names the missing `DARKROOM_GEMINI_API_KEY`.

**Key and contract run.** Matt's key is in the Keychain as `darkroom-gemini`. It's in Google's newer format (two capitals and a dot, ~53 characters, not `AIza…`), so redaction gained a pattern for it (failing test first; checked against the real key without printing it). A free `GET /v1beta/models` returned 200 and listed both models. `DARKROOM_CONTRACT_GEMINI=1 npm run test:contract`: 5 passed in 8 s (one 512px draft, estimated $0.0478, outside the ledger by design).

**Cost benchmark** through the real router and ledger (cap $0.60), the M2 prompt ("a ceramic coffee mug on a wooden desk by a window, morning light, the mug reads DARKROOM in bold letters"):

| Request | Size | Time | Output tokens (image) | Actual | Estimate then |
| --- | --- | --- | --- | --- | --- |
| draft 1:1 (512) | 512×512 | 6.7 s | 1,196 (747) | $0.046179 | $0.047848 |
| draft 3:2 (512) | 624×416 | 10.8 s | 1,172 (747) | $0.046107 | $0.047848 |
| final 1:1 (1K) | 1024×1024 | 9.7 s | 1,602 (1,120) | $0.068658 | $0.070228 |
| final 16:9 (1K) | 1376×768 | 11.0 s | 1,550 (1,120) | $0.068502 | $0.070228 |

Ledger: $0.229446. All four spelled "DARKROOM" correctly, drafts included. Unlike OpenAI, the image token count is flat across aspect ratios, matching the pricing page (747 at 512, 1,120 at 1K). Compared with OpenAI's measured costs: a Gemini draft ($0.046) costs about 9× an OpenAI draft ($0.0053) and about 3.5× an OpenAI square final ($0.0133); a Gemini final costs about 5× an OpenAI square final.

**Seed test** (direct API calls with `generationConfig.seed: 42`, outside the ledger): two 512px drafts gave the same composition, slightly reframed (not byte-identical; mean pixel difference 35/255 at 64×64), while an unseeded draft was a different scene. A 1K final with seed 42 matched the drafts' composition. So the seed carries from draft to final; Gemini now supports `seed`. $0.092 + $0.068.

**Findings:**

- Responses are `image/jpeg`, one part, with a `thoughtSignature` but no `thought: true` parts or interim images, and no `thoughtsTokenCount`. Output runs 414–482 tokens over the `IMAGE` count with no modality. Billing those at the $3/M text and thinking rate gives costs 2.2–2.6% over the per-image list price; at the image rate they'd be 37–59% over, so the text rate is the likely reading. (This first said "within 1%" and "~55%"; corrected after review finding A2.) (Confirmed Oct 4: Google billed $1.214 for the day against Darkroom's $1.215; see the log.)
- Latency 7–11 s, like OpenAI (8–19 s in M2).
- Benchmark images: `~/.darkroom/benchmark-m5/`.

**Spend so far:** about $0.44 ($0.048 contract run + $0.229 benchmark + $0.160 seed test), of the agreed $1.50.

**Acceptance run** (built `dist/`; each case a fresh headless `claude -p` with `--strict-mcp-config`, a scratch MCP config, and only Darkroom tools allowed; keys from the Keychain through the environment only):

1. **Same prompt, four providers** (order `mock,comfyui,openai,gemini`, ComfyUI started for this run): "a lighthouse on a rocky cliff at dusk, a small sign at the gate reads DARKROOM", 3:2 draft, only `provider` changed.

   | provider | model | size | latency | cost | seed |
   | --- | --- | --- | --- | --- | --- |
   | mock | mock-placeholder-v1 | 624×416 | 45 ms | $0 | 2940341155 |
   | comfyui | z-image-turbo-q4_k_m | 624×416 | 117 s | $0 | 423544248 |
   | openai | gpt-image-2.5-flare | 992×672 | 9.2 s | $0.00366 | null |
   | gemini | gemini-3.1-flash-image | 624×416 | 8.3 s | $0.045976 | 1583946297 |

   From the previews, Claude read "DARKROOM" on all three real providers' signs. Nothing skipped, nothing ignored. **Pass.**
2. **Bad key** (order `gemini`, an `AIza`-shaped fake key): Claude quoted `Image generation failed: Gemini rejected the API key (HTTP 400). Check DARKROOM_GEMINI_API_KEY: API key not valid. Please pass a valid API key.` The fake key appeared nowhere in the output. The ledger got one entry, `released` at $0 with the same (redacted) note. **Pass.**
3. **Fallback** (ComfyUI stopped, order `comfyui,gemini`, no `provider`): by default, `No image provider could take this request (comfyui: unhealthy: Can't reach ComfyUI at http://127.0.0.1:8188 (ECONNREFUSED). … ; gemini: not used because comfyui was skipped and this provider costs money; DARKROOM_ALLOW_PAID_FALLBACK=true allows this).` Ledger byte-for-byte unchanged. With `DARKROOM_ALLOW_PAID_FALLBACK=true`: generated on gemini, 512×512, $0.0464, `skipped_providers` naming comfyui as unhealthy. **Pass.**
4. **Over the cap** (order `gemini`, `DARKROOM_DAILY_CAP_USD=0.05`, `provider: "gemini"`): `No image provider could take this request (gemini: daily spend cap reached: $0.1064 of $0.05 already spent or reserved today (UTC), and this request needs about $0.0466. …)`. Ledger byte-for-byte unchanged. **Pass.**

**Eval:** `DARKROOM_PROVIDER_ORDER=gemini DARKROOM_EVAL_BUDGET_USD=1 npm run eval -- --yes` (the default $0.50 budget covers only seven Gemini finals): 10 of 10, median 9.5 s, $0.6854 in total. Sizes: 1264×848 at 3:2, 848×1264 at 2:3, 1376×768 at 16:9. Gemini spelled all three test phrases correctly and followed the detailed instructions (an aperture icon, a camera taken apart), but added text nobody asked for: an invented venue, date, and ticket details on the "minimalist" poster, "RAW HONEY" on the jar, and shop names beside the bakery sign and cafe. The README's comparison now has a Gemini column and a cost table across providers (Matt asked for both mid-M5).

**Process slip:** one commit chain used `;` instead of `&&`, so two commits were made while `npm run check` failed (a test pinned the committed eval at 20 results; it now has 30). Caught before pushing: the eval commit was amended with the test update, and the other commit was checked on its own in a temporary worktree (352 passed).

**Total M5 spend:** Gemini about $1.22 (contract run $0.048, benchmark $0.229, seed tests $0.161, acceptance $0.092, eval $0.685), plus $0.0037 for OpenAI in acceptance run 1. Within the agreed $1.50.

### Oct 3, 2026 (UTC) — eval path validation (after `m4`)

A background security check flagged a Low path-traversal issue in the eval; Matt confirmed it by reading the code. `results.json`'s `image` and `thumb` were accepted as any string, and the thumbnail repair added for review finding A3 joins them onto `eval/` and the eval output directory, so a hand-edited file with `../` paths could make `npm run eval` write a JPEG outside `eval/` (only where nothing existed) or read an arbitrary file as an image; `thumb` also went unescaped into the report's `<img src>`. The MCP server doesn't run this code. Fixed on `fix/eval-path-validation` with failing tests first: loading now requires `image` to be a plain `.png` file name and `thumb` to be `thumbs/<name>.jpg` (the shape `thumbPath()` produces), and a bad file fails with a message naming each bad field. The committed `results.json` still loads. `npm run check`: 300 tests.

### Oct 3, 2026 (UTC) — M4 done (tagged `m4`)

Matt approved and PR #8 was merged (merge commit) after the review fixes. Spend for M4: $0.10 ($0.099975, the OpenAI half of the eval).

### Oct 3, 2026 (UTC) — review of PR #8

A multi-model review of `049885b` (opus and sonnet legs; the Gemini leg was skipped) posted 11 findings in the review body: 3 Medium, 8 Low, all in or around the eval. All fixed, with a failing test first where code changed:

- **A1 (Medium):** thumbnails were named `<prompt>--<provider>.jpg` though results are cached per quality and model too, so a draft or other-model run overwrote the committed finals. Names now carry the quality and a hash of model, aspect ratio, and prompt; the committed thumbnails were renamed (same bytes). Result records now keep the model they're cached under.
- **A2 (Medium), B2:** the report's columns came from the current `DARKROOM_PROVIDER_ORDER`, so `--report` in a default shell dropped the cached openai column, and an unhealthy provider showed as an empty "0 of 10" column. Columns are now every provider with results at that quality, configured or cached.
- **A3 (Medium):** a save or thumbnail failure after a paid generation dropped the image, and the next run paid again. A thumbnail failure no longer fails the result (the next run rebuilds the thumbnail from the saved image), and a save failure keeps the PNG in the temp folder. The rescue moved into `storage.ts` (`rescuePng`), shared with `generate_image`.
- **A11:** a cancelled run exited 0 and rewrote the report. Testing the fix against a real ComfyUI job found that **Ctrl+C left the GPU job running**: tsx forwards SIGINT, so the process got two, and with `process.once` the second killed it before ComfyUI's interrupt went out. The handler now stays registered; a draft cancelled mid-run showed "Interrupting prompt" in ComfyUI's log, an empty queue, exit 130, and the report and results unchanged.
- **A4, B1, A5, A6, A7, A9:** a saved cap refusal named the wrong variable, "at most" on an estimate, $0.0999 vs. $0.10, the lockfile still at 0.0.0, a stale cache key in SPEC.md, and test paths built from `URL.pathname`.

`npm run check`: 293 tests. Spend: $0 (the cancel test used ComfyUI).

### Oct 3, 2026 (UTC) — M4 built and accepted; awaiting review

#### Build notes

Built: MIT license, the eval (`eval/`: prompts, harness, CLI, report, cached results, thumbnails; `npm run eval`), package metadata for 0.1.0, README sections (architecture diagram, packaged install, MCP Inspector smoke test, eval, local vs. OpenAI comparison). `tsx` added as a devDependency. Matt's calls at the start: MIT, eval at `final` on comfyui + openai, he records the GIF, repo stays private and no npm publish for now.

**Acceptance run** (adapted for no publish, see Deviations): `npm run build && npm pack`, then in a new scratch project with an empty npm cache (`npm_config_cache` pointed at a new folder) and a scratch output dir:

1. `claude mcp add darkroom -e DARKROOM_PROVIDER_ORDER=mock -e DARKROOM_OUTPUT_DIR=… -e npm_config_cache=… -- npx -y -p <scratch>/darkroom-mcp-0.1.0.tgz darkroom-mcp`
2. `claude -p 'Use the darkroom generate_image tool to make a 16:9 draft image of "a lighthouse on a cliff at dusk". Then, based only on the returned preview, describe what you see…' --allowedTools mcp__darkroom__generate_image`
3. Claude described the placeholder from the preview (dark maroon background, the prompt text, footer "mock · seed 2895557258 · 688×384") and reported the path, `mock`, 688×384, $0. PNG and sidecar were on disk; `claude mcp list` showed ✔ Connected. **19 s** from step 1 to the answer. **Pass.** The registration was removed afterwards.

npx's own install from an empty cache: about 4 s (82 MB downloaded; sharp's prebuilt binary, no compile).

**MCP Inspector** 2.9.0 CLI: `tools/list` listed the three tools; `tools/call generate_image` returned an image block plus the structured result (mock, 688×384). Commands are in the README.

**Eval** (`final`, `~/.darkroom/eval`, eval budget $0.50):

| Provider | Images | Median latency | Range | Cost |
| --- | --- | --- | --- | --- |
| comfyui (Z-Image Turbo Q4_K_M) | 10 of 10 | 4m 06s | 3m 50s to 4m 22s | $0 |
| openai (`gpt-image-2.5-flare`, `medium`) | 10 of 10 | 9.2 s | 8.3 to 10.9 s | $0.10 ($0.099975) |

OpenAI `medium` finals measured $0.0133 square (projected ~$0.013 in M2), $0.0089 at 3:2 or 2:3, $0.0078 at 16:9 or 9:16. All within the $0.021 estimate.

**Spend:** $0.10 ($0.099975; the OpenAI half of the eval, in the eval's ledger). Nothing else paid.

**Findings:**

- Both models spelled all three test phrases right at `final`. The difference is instruction following: Z-Image drew a lens instead of an aperture, whole cameras instead of a camera taken apart, and "Kraft" printed on a lid instead of a kraft paper label. OpenAI got all three.
- The first ComfyUI final (4m 22s, with model loading and other work on the machine) came within 40 s of the 300 s `COMFYUI_TIMEOUT_MS`. Warm runs were 3m 50s to 4m 12s. No change for now, but a busy machine could hit the default timeout on a `final`.
- `npx <path-to.tgz>` tries to execute the path; a local tarball needs `npx -y -p <tgz> darkroom-mcp`.
- Inspector 2.x's CLI wants the server command before its options (`--cli node dist/index.js -e … --method …`); with options first it looks for a config file and fails.
- Inspector's schema portability check gives 7 warnings, all for nullable fields in `outputSchema` (`"type": ["string", "null"]`). Legal JSON Schema with no effect on Claude Code; left as is.

### Oct 3, 2026 (UTC) — M3 done (tagged `m3`)

Matt approved and PR #7 was merged (merge commit) after the review fixes. Spend for M3: $0.0104 (two OpenAI drafts during acceptance).

### Oct 3, 2026 (UTC) — review of PR #7

A multi-model review of `2ecc14e` posted 4 Low findings inline (nothing Medium or High). All fixed, with a failing test first where code changed:

- **A1:** `list_providers` kept its own provider-to-key-variable table, against the spec's "no provider-specific logic in tools". The map moved to `config.ts` (`API_KEY_VARS`), with a test that it matches `PAID_PROVIDERS` and the variables `loadConfig` reads.
- **B5:** `list_images` counted every read failure as `unreadable` without a trace. A broken sidecar or missing PNG stays quiet; other errors (e.g. EISDIR, EACCES) are now logged to stderr.
- **A2, A7:** a schema description and a test title that no longer matched the code.

Each comment has an inline reply. `npm run check`: 276 tests.

### Oct 3, 2026 (UTC) — M3 built and accepted; awaiting review

#### Build notes

Built: router fallback on failure (the paid gate covers failures as well as skips; refusals, cancels, and explicit providers never fall back), a 60s cache of healthy results, `model` on `ImageProvider`, `list_providers`, `list_images`, README sections for both tools and for fallback. One PR for the milestone, per the new rule in `CLAUDE.md`.

Process notes: `CLAUDE.md` now says one PR per milestone (Matt, start of M3). An `npx prettier` run reformatted the tree mid-M3; it was caught before pushing, the branch was rebuilt without it, and `CLAUDE.md` now says the repo has no formatter. `SPEC.md` now says Gemini gets M2's cost benchmark when it lands after v1 (Matt asked for real Gemini costs).

**Acceptance run** (built `dist/`; each case a fresh headless `claude -p` with `--strict-mcp-config`, a scratch MCP config with `DARKROOM_PROVIDER_ORDER=comfyui,openai`, and only the three Darkroom tools allowed; key from the Keychain through the environment only; prompt "a red bicycle leaning against a brick wall", 1:1 draft, no `provider`):

1. **ComfyUI stopped, flag off.** `list_providers`: comfyui `healthy: false` ("Can't reach ComfyUI at http://127.0.0.1:8188 (ECONNREFUSED)…"); openai `healthy: true` with "Used only when asked for by name: comfyui comes first, and DARKROOM_ALLOW_PAID_FALLBACK is off."; spend $0 of $2. `generate_image` returned: `No image provider could take this request (comfyui: unhealthy: Can't reach ComfyUI at http://127.0.0.1:8188 (ECONNREFUSED). Is it running? Set COMFYUI_URL if it isn't at that address.; openai: not used because comfyui was skipped and this provider costs money; DARKROOM_ALLOW_PAID_FALLBACK=true allows this).` **Pass.**
2. **ComfyUI stopped, `DARKROOM_ALLOW_PAID_FALLBACK=true`.** Served by `openai` / `gpt-image-2.5-flare`, 816×816, 9.4 s, **$0.0052** actual; `skipped_providers` listed comfyui as unhealthy with the same reason. Claude described the preview correctly. `list_providers` then showed $0.0052 spent, $1.9948 remaining. **Pass.**
3. **Generic `OPENAI_API_KEY` only** (the real key, under the generic name; no `DARKROOM_OPENAI_API_KEY`), flag still on. Both the default call and `provider: "openai"` were refused: `openai: unhealthy: DARKROOM_OPENAI_API_KEY is not set. Darkroom ignores a generic OPENAI_API_KEY on purpose, so a key in your shell never spends money by itself`. Spend unchanged. **Pass.**
4. **Extra: failure fallback against a real provider.** ComfyUI running, `COMFYUI_TIMEOUT_MS=15000`, flag on. ComfyUI took the job, timed out, and was interrupted (its log: "Interrupting prompt …", "Processing interrupted"; `/queue` empty right after), then the request went to openai ($0.0052) with `skipped_providers: [{"provider":"comfyui","reason":"failed: ComfyUI didn't finish within 15s (COMFYUI_TIMEOUT_MS, which includes time waiting in ComfyUI's queue). The job was cancelled."}]`. `list_images` (limit 3) listed both new images and the previous comfyui render newest first, 20 total, 0 unreadable. ComfyUI stopped afterward. **Pass.**

`list_images` against the real `~/.darkroom/images` (M0–M2 sidecars): 18 images, 0 unreadable.

**Spend:** two OpenAI drafts, **$0.0104** in the ledger for 2026-10-03 (UTC).

**Findings:**

- With the fallback flag on, Claude volunteered the cost trade-off unprompted ("draft requests will keep going to OpenAI and costing money while ComfyUI is down"), from `skipped_providers` and `list_providers`.
- `--allowedTools` takes a variable number of arguments, so the prompt for `claude -p` has to come before it.

### Oct 2, 2026 — M2 done (tagged `m2`)

Matt approved and PR #5 was merged (merge commit). The first real `medium` final came from Matt's own side-by-side run (`fox-cafe-openai-a651a4cd.png`): 3:2 at 1248×832, 10.8 s, **$0.008875** actual, against a $0.021245 reservation. From the cost, that's about 290 image tokens; scaled by the 3:2-to-square ratio seen for drafts, a `medium` square is ~425 tokens (~$0.013), in line with the third-party ~439. No over-estimate warning; the 700-token estimate stays. Ledger total for the day: $0.1004 (plus ~$0.005 for the contract run outside it). A wrap-up docs PR recorded this, and `m2` was moved onto its merge.

### Oct 2, 2026 — second review of PR #5

A second multi-model review of `e54dcec` posted 6 Low findings inline on PR #5 (nothing Medium or High). Fixed, with failing tests first where code changed:

- **G1:** two sessions writing the shared ledger in the same instant could erase one's fresh reservation, so that call's spend never counted. Settling now restores an erased reservation; the docs describe the race accurately. No cross-process lock (a collision now costs at most one call's amount for a few ms).
- **A5:** the cap-refusal message rounded to cents ("$0.00 of $0.00" for a $0.001 cap); it now shows up to four decimals.
- **A6, A3:** stale wording ("estimated at most"; `high` called the final tier).
- **B1** (deleting the ledger resets the day's spend): documented, not changed. **A2** (deleting the output folder mid-run blocks paid calls until restart): left as is, since it fails closed.

Each comment has an inline reply. `npm run check`: 248 tests.

### Oct 2, 2026 — M2 built, reviewed, benchmarked; awaiting review

#### Build notes

Built: spend ledger (`src/ledger.ts`), paid gate and reserve → generate → settle in the router, `openai` provider, provider contract suite (`test/contract/`), README section on paid generation. All of M2 is one PR, [#5](https://github.com/Matthew-Nelson/darkroom-mcp/pull/5), at Matt's request (it was first split into four stacked PRs, then combined).

Process change mid-M2: the repo moved from committing to `main` to feature branches and reviewed PRs (`CLAUDE.md`, "Branches and PRs").

Docs checked: OpenAI pricing page and image generation guide (`developers.openai.com`), the Images API CLI reference (`POST /images/generations`: sizes, quality, `usage` shape), and Gemini's pricing and image generation docs, for the provider choice.

**Review:** a multi-model review of `4f3ac0b` (`reviews/pr5-4f3ac0b.html`, not committed) verified 9 findings: 1 Medium (a paid image lost if saving failed) and 8 Low. All were fixed in new commits with failing tests first; the mapping is in [the PR comment](https://github.com/Matthew-Nelson/darkroom-mcp/pull/5#issuecomment-5962298030).

**Benchmark and acceptance** (key in the macOS Keychain, passed through the environment; never in config, chat, or files):

1. **Bad key first.** The first call returned HTTP 401: the key had been stored through `security ... -w`'s interactive prompt, which truncates at 128 characters (OpenAI project keys are 164). Nothing was charged; the ledger released the reservation, as designed. README now says to pass the key with `-w "$(pbpaste)"`.
2. **Cost benchmark** through the real router and ledger (cap $0.50), prompt "a ceramic coffee mug on a wooden desk by a window, morning light, the mug reads DARKROOM in bold letters":

   | Request | Size | Time | Image tokens | Actual | Estimate then |
   | --- | --- | --- | --- | --- | --- |
   | draft (low) 1:1 | 816×816 | 9.7 s | 171 | $0.005275 | $0.019485 |
   | final (high) 1:1 | 1024×1024 | 19.0 s | 1,756 | $0.052825 | $0.149058 |
   | final (high) 16:9 | 1360×768 | 14.4 s | 987 | $0.029755 | $0.148505 |

   "DARKROOM" was spelled correctly in all three; the `low` draft looked nearly as good as the `high` square final. Tokens don't follow pixel count (16:9 used 44% fewer than 1:1 at the same pixels). Estimates were recalibrated per tier from these numbers (now about $0.007 draft, $0.066 final; tests pin each at or above the recorded cost and within 1.5×), and the recorded responses replaced the hand-made success fixture.
3. **Real contract suite:** `DARKROOM_CONTRACT_OPENAI=1 npm run test:contract`: 5 passed (one draft, about $0.005, outside the ledger by design).
4. **Same prompt, three providers** (fresh headless Claude Code; MCP config with `DARKROOM_PROVIDER_ORDER=comfyui,mock,openai`, key only in Claude Code's environment, which the server inherited): prompt "a lighthouse on a rocky cliff at dusk, a small sign at the gate reads DARKROOM", 3:2 draft, only `provider` changed.

   | provider | model | size | latency | cost |
   | --- | --- | --- | --- | --- |
   | mock | mock-placeholder-v1 | 624×416 | 47 ms | $0 |
   | comfyui | z-image-turbo-q4_k_m | 624×416 | 100 s | $0 |
   | openai | gpt-image-2.5-flare | 992×672 | 8 s | $0.00366 (actual) |

   From the previews, Claude read the sign as "DARKOOM" on comfyui (draft size) and "DARKROOM" on openai. **Pass.**
5. **Over the cap:** same setup with `DARKROOM_DAILY_CAP_USD=0.01`, `provider: "openai"`. Claude quoted: `No image provider could take this request (openai: daily spend cap reached: $0.09 of $0.01 already spent or reserved today (UTC), and this request needs about $0.0195. Raise DARKROOM_DAILY_CAP_USD, or wait for the UTC day to roll over).` The ledger file was byte-for-byte unchanged. **Pass.**

**Spend:** $0.0915 in the ledger (one released 401, four settled calls) plus about $0.005 for the contract run: about **$0.097** in total, against an agreed budget of $0.25.

**Findings:**

- OpenAI is fast (8–19 s versus 100 s for a local draft) and spelled the test word right every time; Z-Image misspelled it once at draft size.
- The response includes an undocumented `data[].generation_id`; `revised_prompt` is absent for these models.
- Claude Code passes its own environment to stdio MCP servers, so keys can stay out of `~/.claude.json`.
- **Decision (Matt, after viewing the images): `final` uses `medium`, not `high`.** `high` cost ~10× the `low` draft for little visible gain. `medium` wasn't measured; its estimate (700 tokens, ~$0.021) is set above the third-party count of ~439 tokens for a square (that source was exact on our `high` square, 1,756 tokens, and close on `low`, 196 vs. 171), and the router warns if a real cost exceeds it. Benchmark images: `~/.darkroom/benchmark-m2/`.

### Oct 2, 2026 — post-M1 fixes from the baseline review

A multi-model review of the M1 code (`reviews/baseline-m1-6e51a21.html`, not committed) verified two Medium findings, both fixed here with a failing test first:

- A websocket frame that parses to `null` crashed the whole server: the listener read `msg.data` outside the `JSON.parse` try/catch, and listener errors are uncaught. Non-object frames are now dropped.
- `COMFYUI_TIMEOUT_MS` had no upper bound. Node clamps timers above 2^31 − 1 ms to 1 ms, so a huge value failed every request at once. Config now rejects values above 2147483647.

`npm run check` passes (127 tests). The review's Low findings (mostly the cancel path overstating what it stopped) are not addressed yet.

### Oct 2, 2026 — M1 done (tagged `m1`)

Matt approved after running the M1 smoke-test checklist locally (draft, draft → final, variation, progress, Esc cancel stopping the GPU job, ComfyUI stopped with default and explicit provider, timeout, missing plugin, `npm run test:comfyui`): all passed. Review change: free providers now report an actual $0 (`cost_is_estimate: false`).

#### Build notes

Built: `quality` tiers by pixel count; `workflows/zimage.json` + `zimage.map.json` with a zod-validated loader; `comfyui` provider (submit, poll, fetch, actual size from the PNG, timeout including queue wait, targeted cancel, health check via `/system_stats` + `/object_info`, websocket step progress); MCP progress notifications in `generate_image`; offline fixtures recorded from ComfyUI 0.38.0 (`test/fixtures/comfyui/`); `npm run test:comfyui`; README section on local setup.

Docs checked: ComfyUI 0.38.0 source on this machine (`server.py`: client-chosen `prompt_id`, targeted `/interrupt`, `/queue` delete, `/api/jobs/{id}/cancel`; websocket `progress` messages go only to the submitting `client_id`); MCP SDK 1.31 client (`DEFAULT_REQUEST_TIMEOUT_MSEC` 60s, `resetTimeoutOnProgress` opt-in); Claude Code docs (`mcp.md`, `env-vars.md`) for tool timeouts.

**Acceptance run:**

1. Re-registered: `claude mcp add darkroom -e DARKROOM_PROVIDER_ORDER=comfyui,mock -- node "$PWD/dist/index.js"` (local scope; ✔ Connected).
2. **Final image.** Fresh headless session, with only the Darkroom tool allowed: `claude -p 'Use the darkroom generate_image tool to make a quality "final", 3:2 image of: "a ceramic coffee mug on a wooden desk by a window, morning light, the mug reads DARKROOM in bold letters". Do not pass provider. ...'`. Result: `comfyui` / `z-image-turbo-q4_k_m`, 1248×832, seed 2788901362, 234,414 ms (3m54s), $0, nothing skipped. Saved `~/.darkroom/images/a-ceramic-coffee-mug-on-a-wooden-desk-by-a-window-morning-2a0f88d0.png` (1.9 MB) plus its sidecar. From the preview, Claude described a white mug on a wooden desk by a window with "DARKROOM" spelled correctly. Claude Code's debug log showed "still running" every 30s and then "completed successfully in 3m 54s", with no timeout. **Pass.**
3. **Progress token.** Wrapped the server in `tee` to record Claude Code's requests: `tools/call` carries `"_meta":{"claudecode/toolUseId":"…","progressToken":2}`, so the notifications are delivered.
4. **GGUF plugin removed.** Moved `~/ComfyUI/custom_nodes/ComfyUI-GGUF` out of the folder, restarted ComfyUI, and asked headless Claude Code to generate with `provider: "comfyui"`. It quoted: `No image provider could take this request (comfyui: unhealthy: ComfyUI is missing the UnetLoaderGGUF, CLIPLoaderGGUF nodes: install the ComfyUI-GGUF custom node (https://github.com/city96/ComfyUI-GGUF) into ComfyUI's custom_nodes folder and restart ComfyUI.).` Then put the plugin back and stopped ComfyUI. **Pass.**

**`npm run test:comfyui`** (real server, 2m01s): health ok; 512×512 draft in 98s with steps 1–8 reported; aborting at step 1 left ComfyUI's queue empty within about one sampler step (the GPU stopped).

**Findings:**

- Sampling runs ~10s/step at 512px and ~26s/step at 1024px. Model loading (text encoder on the CPU) is ~10s of each run.
- ComfyUI only sends websocket progress to the `client_id` that submitted the job, so Darkroom opens its own socket per request.
- Node's `fetch` rejects some ports outright ("bad port", e.g. 9). The "can't reach" message now falls back to the cause's message when there's no error code.
- Claude Code logs MCP server stderr only during startup, so server logs after `ready` aren't visible in `~/.claude/debug/`.

### Oct 2, 2026 — M0 done (tagged `m0`)

Matt approved after seeing a placeholder image in his own Claude Code session.

#### Build notes

Built: strict TS scaffold, ESLint, vitest, CI (Node 20/22/24), zod config validation, `ImageProvider` interface, `mock` provider, storage (slug + unique id, realpath pinning, exclusive create, JPEG preview), M0 router, `generate_image` with `outputSchema`, stdio entry point, README.

**Acceptance run:**

1. `npm run build`, then `claude mcp add darkroom -e DARKROOM_PROVIDER_ORDER=mock -- node "$PWD/dist/index.js"` (local scope). `claude mcp get darkroom`: ✔ Connected.
2. Fresh headless session, with only the Darkroom tool allowed so it couldn't read the file from disk: `claude -p 'Use the darkroom generate_image tool to make a 3:2 draft image of "a lighthouse on a cliff at dusk, gulls overhead". Then, based only on the image preview..., describe exactly what you see...'`.
3. Result: Claude called `generate_image` (`aspect_ratio: 3:2`, `quality: draft`) and got a 768×512 PNG saved to `~/.darkroom/images/a-lighthouse-on-a-cliff-at-dusk-gulls-overhead-645745db.png` plus its sidecar, in 187 ms, $0. From the preview alone it described a flat dark purple background, quoted the prompt text verbatim, and read the footer `mock · seed 89944026 · 768×512`, which matches the tool's seed. **Pass.**

**Preview payload vs. Claude Code's MCP output limit:**

- Claude Code's limit is `MAX_MCP_OUTPUT_TOKENS` (default 25,000; warns above 10,000). The docs don't say how image blocks count.
- Preview sizes (JPEG q80, max 768px): the mock draft is 9 KB (12,132 base64 chars). Real renders from the spike (Z-Image, Flux, SDXL at 1024px, previewed at 768×768) are 33–46 KB (45–63K base64 chars), which would be 11–16K tokens if counted as chars/4.
- Probe: a throwaway server returned the worst case (SDXL, 62,752 base64 chars) to `claude -p`, at the default limit and with `MAX_MCP_OUTPUT_TOKENS=2000`. Both times the image arrived intact with no warning or truncation, and Claude described it correctly. **So image blocks aren't counted by base64 length; a 768px preview has at least 8× headroom.** No change to the 768px cap needed.

**Findings:**

- **Claude Code shows the model `structuredContent` (as JSON) instead of the tool's text blocks** when both are present. The readable summary in the text block only reaches other clients. Anything Claude must see (skip reasons, warnings, guidance) has to live in `structuredContent`.
- Claude Code saves each returned image under `~/.claude/projects/<project>/tool-results/` and adds an `[Image: source: <path>]` text block next to it.

### Oct 2, 2026 — spec review and local model spike

- Stress-tested the spec and revised it: closed paid-spend loopholes, moved the ledger/cap before the first paid call, swapped `width`/`height` for `aspect_ratio`, cut v1 to mock + comfyui + one paid provider.
- Installed ComfyUI at `~/ComfyUI` and timed SDXL, Flux schnell, and Z-Image Turbo on the M3/16GB. Chose **Z-Image Turbo** as the default local model (best text rendering). Results, model sources, and findings are in `SPEC.md` under "Local model spike results".
- Spec changes from the spike: `quality: draft | final`, 300s ComfyUI timeout, required progress notifications, template mapping files listing model files, seed-variety guidance for Z-Image.
- Set up `CLAUDE.md`, this file, and `scripts/bench-comfyui.py`.
