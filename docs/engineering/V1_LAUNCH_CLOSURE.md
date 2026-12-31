# V1 launch closure

Readiness target: 2027-01-05. Owner direction: fix existing functionality, add no new
features, and defer unfinished or uncleared scope rather than extending the
schedule. The target is not permission to publish an uncleared artifact.

## First work batch — 2026-12-30

- Baseline: main at ceb5543754915588a615ebfd98e8e85472bbac5d.
- Both CP03 navigation failures reproduced: the VM fixtures lacked
  document.body.classList after the compact in-game shell change.
- Updated the fixtures and asserted body class activation and cleanup; retained
  timer and exclusive-screen assertions. Focused CP03 suite: 7/7 passed.
- Dependency-free audit subset: 46/46 passed after the fixture change. Full
  dependency-installed build and browser checks have not yet been run.
- Added a read-only GitHub Actions engineering verification workflow (no Pages
  deployment, no artifact upload, no secrets and no release-gate bypass).
- Later local Codex edits are not visible on the remote baseline; reconcile
  those changes before altering Vite, the geography registry or clearance tests.

## P0: public deployment containment

Current GitHub Pages history shows a Jekyll/raw-source deployment, not the
compiled Vite artifact. The live game cannot start because its TypeScript
gameplay bridge is not built. The Pages source must be disabled or switched
away from branch publishing by the repository owner. Do not publish a normal
development build: it contains geographically uncleared assets.

Future deployment must publish only the authorized, inspected artifact from the
public-beta build, with the correct root/subpath and no candidate data or raw
source. Do not add an automatic deployment workflow until the release gate and
owner acceptance are satisfied.

## Remaining launch checklist

- [ ] Reconcile newer local work with the release branch; preserve source files.
- [ ] Run full CI checks; fix failures without weakening assertions.
- [ ] Lock launch geography scope; exclude uncleared assets and records from
      every public route, asset, cache and build output.
- [ ] Resolve or expressly defer Firebase accounts/cloud; verify the shipped
      dependency graph and privacy/feedback obligations.
- [ ] Run physical-device, browser, accessibility and performance verification
      on the exact restricted scope; verify the public-beta artifact.
- [ ] Obtain founder approval of scope, geography policy and hosting.
- [ ] Publish the approved artifact only; verify game start and core flows.

## Deferred work (not a launch dependency)

- Unapproved candidate maps, fact cards, OpenTDB and external geography records:
  retain sources, manifests and review notes; no runtime promotion.
- Full regional coverage or map expansions beyond an approved V1 subset.
- Production accounts and cross-device cloud sync if their security and live
  acceptance are not completed in the allotted week; preserve implementation.
- Leaderboards, multiplayer, seasons, new game types, further redesigns.

Do not mark any geography, license, security or owner approval as complete
based merely on the deadline, a green build or an automated test result.

## Private verification at 10422f864aa1c0d7fa84b6cbb4d4f76abd2fe360

Node 24.24.0, clean lockfile install, Python 3.13 with the pinned CP05
requirements installed via uv. The CP04 VM now represents missing optional
keyboard controls. Firebase unit tests configure only mocked clients. Emulator
project lookup runs inside the existing emulator suite. No assertions changed.

- npm run check passed 114 legacy and 35 unit tests, TypeScript, ESLint,
  Prettier and the production build.
- npm run test:e2e with one worker and MAPMASTER_BROWSER_PATH pointing to
  standalone Chromium 158.0.8127.0 passed 330 cases with zero failures.
  Development passed 128 and skipped 9. Production at root and at /mapmaster/
  each passed 101 and skipped 36. Existing project conditions and the disabled
  Firebase emulator suite account for 81 skips. Physical devices, other engines,
  live accounts, cloud sync and hosted Pages remain unverified.
- Private QA only. The 52 files in MapMaster-PRIVATE-QA-only.zip matched
  dist-e2e-subpath byte for byte. ZIP SHA-256
  `94865c24c1b2bb9ae4937c057663764297574bd062f474e0671892965ffa6b01`.
  This local archive contains uncleared assets. Do not redistribute or deploy.
- The public-beta build correctly refused Australia, Brazil, Canada, China,
  Germany, Japan, Spain, UAE, USA and World SVGs. Obtain the later local
  clearance branch or ZIP before reconciling approved geography, data and
  licenses. Keep accounts and cloud sync deferred. Repeat acceptance on an
  approved restricted artifact and obtain owner sign-off before hosting.
