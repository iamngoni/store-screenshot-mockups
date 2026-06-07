# Store Screenshot Mockups

A skill for creating **store-safe marketplace screenshot mockups** from real app
captures. It produces upload candidates for the iOS App Store, Google Play, the
Mac App Store, the Microsoft Store, and iPad/tablet/desktop/web listings while
keeping the submitted product UI faithful to the actual shipped app.

## What it does

The core rule is simple: **preserve the real app UI**. Store screenshots must
represent the app a user can actually open. This skill helps you:

- Run the real app and capture raw simulator/device screenshots.
- Triage candidates that show the app's core value.
- Composite the exact captured screen into a designed marketing canvas (phone
  frame, headline, background, badges, route lines).
- Pick the right output mode and keep upload candidates separate from
  exploration.
- Validate every asset against platform pixel requirements before submission.

It explicitly does **not** redraw, restyle, or generate a fake replacement UI for
upload candidates. Generated concepts that redraw the product are treated as
visual direction only.

## Output modes

| Mode | Upload-safe? | Description |
|------|:---:|-------------|
| `raw` | ✅ | Exact simulator/device screenshots, no framing. |
| `store-safe-exact` | ✅ | Designed mockups where the phone content is the **exact** raw screenshot layer. |
| `image-gen-direction` | ❌ | Generated concepts for art direction only — never uploaded unless the product UI is still the exact screenshot layer. |

## Repository layout

```text
store-screenshot-mockups/
├── SKILL.md                       # Skill definition: core rule, workflow, guardrails
├── agents/
│   └── openai.yaml                # OpenAI/Codex agent interface config
├── references/
│   ├── store-safe-rules.md        # Safe vs unsafe enhancements + triage checklist
│   └── visual-direction.md        # Art-direction archetypes (wrapper, never the app)
└── assets/
    └── 1–5.png                    # Visual-direction example compositions
```

## Workflow at a glance

1. **Confirm platform requirements** — target device class and required pixel
   dimensions (e.g. iOS 6.7-inch `1290x2796`).
2. **Run the real app** — prefer native simulators; seed richer demo data in
   code/fixtures rather than painting it into the screenshot.
3. **Capture raw screenshots** — save per platform under `store/<platform>/screenshots/raw/`.
4. **Triage candidates** — keep screens that show core value; reject duplicates,
   errors, empty/loading states.
5. **Choose output mode** — `raw`, `store-safe-exact`, or `image-gen-direction`.
6. **Build store-safe mockups** — real screenshot as a single image layer plus
   truthful surrounding copy.
7. **Validate** — correct size, real UI, shipped theme, no gibberish or
   unsupported claims, no private data.

## Recommended output folders

```text
store/
  ios/
    screenshots/
      raw/
      mockups/
        store-safe-exact/
        image-gen-direction/
  macos/
    screenshots/
      raw/
      mockups/
        store-safe-exact/
        image-gen-direction/
```

Keep rejected explorations out of the upload-candidate folders so they are never
mistaken for deliverables.

## See also

- [`SKILL.md`](SKILL.md) — full skill definition and image-generation guardrails.
- [`references/store-safe-rules.md`](references/store-safe-rules.md) — safe/unsafe
  enhancements and the triage checklist.
- [`references/visual-direction.md`](references/visual-direction.md) — art-direction
  archetypes for the canvas around the device.
