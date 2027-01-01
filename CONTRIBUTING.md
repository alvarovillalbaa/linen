# Contributing to Linen

Read [the repository rules](AGENTS.md), [product contract](docs/spec.md), [implementation contract](docs/implementation-contract.md) and [publishing research](docs/research/2026/10-27/source-and-publishing.md). Keep publishing disabled while capacity and provider checks are pending. A contribution to the local editor needs no hosted resources.

## Start with a small, reproducible change

- **Layout.** Describe the ordered card list, sizes, viewport and expected placement. Show the mobile and desktop cases. Preserve source order for keyboard users.
- **Media or export.** Use small fixtures you can redistribute. Document the expected accepted and rejected inputs. Check the shared renderer and archive path together when markup changes.
- **Documentation.** Try a [profile recipe](docs/launch/use-cases.md). Identify the exact step and expected result. Distinguish the two-card study from the full editor and hosted service.

Keep changes to the shared model coordinated with its owner. Treat draft text as text. Never include a real recovery file, editor capability, private media or deployment credential in a patch, screenshot or exported example.

## Check the change

Use Node 24. Follow the [development prerequisites](README.md#development), including storage preflight and current execution limits, before installing dependencies or building. With an approved environment, use `npm run check` for source paths and parsing. Use focused frontend fixtures for model, media, archive or renderer changes. The full command is `npm run test:frontend`. Keep prior failures and avoid repeating unchanged qualification runs.

Submit a focused pull request with reproduction steps, expected behavior, observed evidence and checks still pending. Dated evidence belongs in `docs/results/`. Source checks cannot establish browser durability or hosted ownership. Use the separate approval and evidence process in `AGENTS.md` for those claims.

See the [MIT license](LICENSE).
