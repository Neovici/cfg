# [2.12.0](https://github.com/Neovici/cfg/compare/v2.11.1...v2.12.0) (2026-05-20)

## 2.15.4

### Patch Changes

- 03dc0b2: fix(web): remove obsolete firefox concurrency 1 workaround

  The firefox launcher no longer forces `concurrency: 1`. It was a temporary
  fix for firefox 135 unable to run tests in the same file in parallel
  (modernweb-dev/web#2907), fixed upstream in playwright 1.52. Firefox now
  follows the global test runner concurrency like chromium does.

## 2.15.3

### Patch Changes

- f769735: Pin the GitHub-hosted jobs in the reusable workflows to Ubuntu 24.04.

## 2.15.2

### Patch Changes

- c1056ce: Run the reusable CI workflows on Node.js 26.

## 2.15.1

### Patch Changes

- 9e5beb5: fix(eslint): swap `no-duplicate-imports` for `import/no-duplicates`

  The core `no-duplicate-imports` rule reports a type-only import of a
  module that is also imported for side effects — e.g. a web-component
  test that loads the element via `import '../src/cosmoz-slideout'` and
  separately imports `SlideoutBase` as a type. The pairing is
  deliberate: bundlers erase named imports whose usages are all in type
  positions, so the side-effect import is the only form guaranteed to
  load the element and register it with `customElements.define`. The
  core rule has no option to allow this, forcing disable comments.

  `import/no-duplicates` (of eslint-plugin-import, already a dependency
  and already loaded by this config) checks type-only and value imports
  in separate buckets, so a side-effect + type pair is not reported,
  while duplicate value imports — and the mergeable-import autofix —
  still are.

  Repos that carry `eslint-disable-next-line no-duplicate-imports`
  comments can remove them after upgrading.

## 2.15.0

### Minor Changes

- b6016ed: Add a Storybook preset that stops the CSS minifier downleveling `light-dark()`

  vite 8 minifies CSS with lightningcss, whose default targets predate
  `light-dark()` support. Left alone it rewrites every call into
  `var(--lightningcss-light, A) var(--lightningcss-dark, B)`; neither var is
  defined anywhere, so the values concatenate into garbage and every semantic
  colour in `@neovici/cosmoz-tokens` v4 computes to transparent. Storybooks look
  fine locally on vite 7 and break the moment a lockfile floats to vite 8.

  Opt in from `.storybook/main.js`:

  ```js
  addons: ['@neovici/cfg/storybook/preset.mjs'],
  ```

  That pins `build.cssTarget` to the light-dark support floor (Chrome/Edge 123,
  Firefox 120, Safari 17.5) so the minifier leaves the calls alone. Older
  browsers are covered by the tokens `fallback.css`. A `cssTarget` you set
  yourself is left alone.

## 2.14.0

### Minor Changes

- 4f408f4: feat: only check runtime dependencies for duplicates

  `check-duplicate-components` now skips lockfile packages flagged `dev`.
  npm marks an entry `dev: true` only when it's reachable exclusively via
  devDependencies — such packages never ship in a consumer's tree, so
  duplicates among them cannot cause runtime
  `customElements.define` conflicts.

  Runtime dependencies keep the full strictness: any package reachable
  through non-dev edges is still validated, including nested copies
  caused by range conflicts between runtime deps.

## 2.13.1

### Patch Changes

- a19f56b: Fix changesets/action v2 input names in foundry workflow: `publish` → `publish-script`, `commit` → `commit-message`, `title` → `pr-title`. Restores the "Create Release Pull Request or Publish" step for cfg and all repos consuming `foundry.yml@master`. Fixes FE-1114

## 2.13.0

### Minor Changes

- 9fa342c: Replace semantic-release with changesets for release management.

### Features

- add foundry reusable workflow with changesets ([#194](https://github.com/Neovici/cfg/issues/194)) ([427477b](https://github.com/Neovici/cfg/commit/427477bd6cb4dfb86e9cf7d0e3a7a276e71271eb))

## [2.11.1](https://github.com/Neovici/cfg/compare/v2.11.0...v2.11.1) (2026-04-01)

### Bug Fixes

- **workflows:** skip preview deployments for Dependabot PRs ([#157](https://github.com/Neovici/cfg/issues/157)) ([2c16a9d](https://github.com/Neovici/cfg/commit/2c16a9db46ad7dd2c69e670388a872dac97f296d))

# [2.11.0](https://github.com/Neovici/cfg/compare/v2.10.1...v2.11.0) (2026-02-24)

### Features

- enable ! breaking change indicator support in semantic-release ([#133](https://github.com/Neovici/cfg/issues/133)) ([150749d](https://github.com/Neovici/cfg/commit/150749ddcdc0bda584f47fff6596d841f23bd79f))

## [2.10.1](https://github.com/Neovici/cfg/compare/v2.10.0...v2.10.1) (2026-02-23)

### Bug Fixes

- remove duplicate components check step ([#132](https://github.com/Neovici/cfg/issues/132)) ([e3bca98](https://github.com/Neovici/cfg/commit/e3bca985de30c911c74d4823335366edbc0c6d1e))

# [2.10.0](https://github.com/Neovici/cfg/compare/v2.9.0...v2.10.0) (2026-02-20)

### Features

- **ci:** support multiple allowed users in automerge workflow ([#130](https://github.com/Neovici/cfg/issues/130)) ([cb0e08f](https://github.com/Neovici/cfg/commit/cb0e08fa5f71b5091d3807a12cd36da07e765421))

# [2.9.0](https://github.com/Neovici/cfg/compare/v2.8.4...v2.9.0) (2026-02-19)

### Features

- check additional singleton packages for duplicates ([#128](https://github.com/Neovici/cfg/issues/128)) ([d15b1ad](https://github.com/Neovici/cfg/commit/d15b1ad031256136ab5b70d8784985861a557c03))

## [2.8.4](https://github.com/Neovici/cfg/compare/v2.8.3...v2.8.4) (2026-02-18)

### Bug Fixes

- **ci:** filter automerge job by substring match ([#127](https://github.com/Neovici/cfg/issues/127)) ([4a79ff9](https://github.com/Neovici/cfg/commit/4a79ff981a5502bc36214e550f475123a6f67e6d))

## [2.8.3](https://github.com/Neovici/cfg/compare/v2.8.2...v2.8.3) (2026-02-18)

### Bug Fixes

- **ci:** use GITHUB_REPOSITORY in REST API path and add merge-method input ([#126](https://github.com/Neovici/cfg/issues/126)) ([40cee8d](https://github.com/Neovici/cfg/commit/40cee8dfcb969f906fce2eeb0e012ed5956f4537))

## [2.8.2](https://github.com/Neovici/cfg/compare/v2.8.1...v2.8.2) (2026-02-17)

### Bug Fixes

- **ci:** use REST API for check polling in automerge ([#125](https://github.com/Neovici/cfg/issues/125)) ([7136cc4](https://github.com/Neovici/cfg/commit/7136cc4cfaa0a5fea1cf083f8c659671a48b7491))

## [2.8.1](https://github.com/Neovici/cfg/compare/v2.8.0...v2.8.1) (2026-01-28)

### Bug Fixes

- detect transitive @playwright/test dependency for browser installation ([#108](https://github.com/Neovici/cfg/issues/108)) ([900b009](https://github.com/Neovici/cfg/commit/900b009d67c51ab0522c4ae7ea509e6b2d721eb0))

# [2.8.0](https://github.com/Neovici/cfg/compare/v2.7.6...v2.8.0) (2026-01-28)

### Features

- add duplicate web component detection ([#107](https://github.com/Neovici/cfg/issues/107)) ([0654a6d](https://github.com/Neovici/cfg/commit/0654a6da6425c3a1b2c043f1a4a859281a75df10))

## [2.7.6](https://github.com/Neovici/cfg/compare/v2.7.5...v2.7.6) (2026-01-19)

### Bug Fixes

- grant permissions to actions features (workflows, runs) ([0e1cf6e](https://github.com/Neovici/cfg/commit/0e1cf6e7892f9d7c477ecaa5a4142d33dd815ad3))

## [2.7.5](https://github.com/Neovici/cfg/compare/v2.7.4...v2.7.5) (2025-12-10)

### Bug Fixes

- cleanup unused permissions ([7daadb3](https://github.com/Neovici/cfg/commit/7daadb37287a0fbfca697f23a211da2233e52757))

## [2.7.4](https://github.com/Neovici/cfg/compare/v2.7.3...v2.7.4) (2025-12-10)

### Bug Fixes

- retry running it from main.yml ([f8b8c06](https://github.com/Neovici/cfg/commit/f8b8c06600957d92325bb334f72154741469ed34))

## [2.7.3](https://github.com/Neovici/cfg/compare/v2.7.2...v2.7.3) (2025-12-10)

### Bug Fixes

- try to run directly ([f4e37b8](https://github.com/Neovici/cfg/commit/f4e37b8a619a42def7fc51ace4a0fbd5dc107233))
- update workflow to use Neovici's forge.yml ([329f3b6](https://github.com/Neovici/cfg/commit/329f3b6e2f761e9ac78b31612606eaeeb555fdb6))

## [2.7.2](https://github.com/Neovici/cfg/compare/v2.7.1...v2.7.2) (2025-11-21)

### Bug Fixes

- **prettier:** plugin was not loading properly ([5d511fe](https://github.com/Neovici/cfg/commit/5d511fe5771630e615ee54792ef0fcac5ec2cdfd))

## [2.7.1](https://github.com/Neovici/cfg/compare/v2.7.0...v2.7.1) (2025-11-20)

### Bug Fixes

- semantic-release config ([f96db5f](https://github.com/Neovici/cfg/commit/f96db5f46d443f5a8b123a357ea2c2f36ae7dd19))

# [2.7.0](https://github.com/Neovici/cfg/compare/v2.6.8...v2.7.0) (2025-10-22)

### Bug Fixes

- update mocha eslint import ([7c147de](https://github.com/Neovici/cfg/commit/7c147def87fc7607b9416fa2b2b7d57a0562faee))

### Features

- update dependencies ([f7bf189](https://github.com/Neovici/cfg/commit/f7bf18922f318d0cbb5f20ffb396cce520bb66a2))

## [2.6.8](https://github.com/Neovici/cfg/compare/v2.6.7...v2.6.8) (2025-10-11)

### Bug Fixes

- automerge stop if failure ([66300f9](https://github.com/Neovici/cfg/commit/66300f9ec4b0881f5e8a2f3cb136071c24f3d1f3))

## [2.6.7](https://github.com/Neovici/cfg/compare/v2.6.6...v2.6.7) (2025-10-10)

### Bug Fixes

- indentation ([107d9db](https://github.com/Neovici/cfg/commit/107d9db12e029612f8d524b51c81adecf9d76ade))

## [2.6.6](https://github.com/Neovici/cfg/compare/v2.6.5...v2.6.6) (2025-10-10)

### Bug Fixes

- conditionally secret token ([9fc8e97](https://github.com/Neovici/cfg/commit/9fc8e976b9d8212712f27d72cd3a91c913939a54))

## [2.6.5](https://github.com/Neovici/cfg/compare/v2.6.4...v2.6.5) (2025-10-10)

### Bug Fixes

- automerge workflow ([e794eae](https://github.com/Neovici/cfg/commit/e794eae6223acaddeacafa7fc71e518f00a365f2))

## [2.6.4](https://github.com/Neovici/cfg/compare/v2.6.3...v2.6.4) (2025-10-08)

### Bug Fixes

- permissions and checks exit code ([19397da](https://github.com/Neovici/cfg/commit/19397daef580e0dffe07147cb966ba0ca2837e8e))

## [2.6.3](https://github.com/Neovici/cfg/compare/v2.6.2...v2.6.3) (2025-10-08)

### Bug Fixes

- **automerge:** deduplicate code ([a4bea01](https://github.com/Neovici/cfg/commit/a4bea01602e33eeb33270bf837b2611637cfc1af))

## [2.6.2](https://github.com/Neovici/cfg/compare/v2.6.1...v2.6.2) (2025-10-07)

### Bug Fixes

- **automerge:** wait until checks finish but not itself ([496c1a2](https://github.com/Neovici/cfg/commit/496c1a2e9fbca2cabdbd0dc2744af076f1ff5e22))

## [2.6.1](https://github.com/Neovici/cfg/compare/v2.6.0...v2.6.1) (2025-09-17)

### Bug Fixes

- **automerge:** check only required jobs ([5f7f819](https://github.com/Neovici/cfg/commit/5f7f81937a6dbd9202455b5c0078692d3a8b18f2))

# [2.6.0](https://github.com/Neovici/cfg/compare/v2.5.0...v2.6.0) (2025-09-17)

### Bug Fixes

- add workflow_call ([886a86b](https://github.com/Neovici/cfg/commit/886a86b7971748f211ccd50eb6695fa403b129a5))
- aprrove when semver-patch ([8d54f02](https://github.com/Neovici/cfg/commit/8d54f0296533ea250e8bc27a6108412d2240bd9c))
- automerge filename a short one ([8fd3fc0](https://github.com/Neovici/cfg/commit/8fd3fc03a72d3bb7cdf708e146626ea8dfec0ab2))
- **ci:** add new trigger ([9a0b74a](https://github.com/Neovici/cfg/commit/9a0b74a46afad4cb89b76a92545ac590c488732f))
- **ci:** automerge env ([287dc13](https://github.com/Neovici/cfg/commit/287dc133f3d429745daee571b250fb91fc003836))
- **ci:** automerge env ([7f58c91](https://github.com/Neovici/cfg/commit/7f58c91130f40dd1a4ed851bad3a72b3091ee2fc))
- **ci:** automerge version ([5895c3e](https://github.com/Neovici/cfg/commit/5895c3eb5220e7310cf09dc6eec24dda99ca6c18))
- **ci:** change woorkflow config ([829e82a](https://github.com/Neovici/cfg/commit/829e82a81f005f27f797322068dae0f45b522960))
- the workflow wait the checks to start ([c349a7a](https://github.com/Neovici/cfg/commit/c349a7ac74e26e2f464ea491f83319b1a9107cde))
- use node 24 ([3052212](https://github.com/Neovici/cfg/commit/3052212cd3284ce0575a08e47b0cc0e98988d2ea))
- wait checks with gh ([45e69b5](https://github.com/Neovici/cfg/commit/45e69b5a9c319ff461f353ad22e9890530f31622))

### Features

- force release ([e15307e](https://github.com/Neovici/cfg/commit/e15307e0e81669cf4e4e3b75720259a342468b94))

## [2.5.1](https://github.com/Neovici/cfg/compare/v2.5.0...v2.5.1) (2025-09-17)

### Bug Fixes

- add workflow_call ([886a86b](https://github.com/Neovici/cfg/commit/886a86b7971748f211ccd50eb6695fa403b129a5))
- aprrove when semver-patch ([8d54f02](https://github.com/Neovici/cfg/commit/8d54f0296533ea250e8bc27a6108412d2240bd9c))
- automerge filename a short one ([8fd3fc0](https://github.com/Neovici/cfg/commit/8fd3fc03a72d3bb7cdf708e146626ea8dfec0ab2))
- **ci:** add new trigger ([9a0b74a](https://github.com/Neovici/cfg/commit/9a0b74a46afad4cb89b76a92545ac590c488732f))
- **ci:** automerge env ([287dc13](https://github.com/Neovici/cfg/commit/287dc133f3d429745daee571b250fb91fc003836))
- **ci:** automerge env ([7f58c91](https://github.com/Neovici/cfg/commit/7f58c91130f40dd1a4ed851bad3a72b3091ee2fc))
- **ci:** automerge version ([5895c3e](https://github.com/Neovici/cfg/commit/5895c3eb5220e7310cf09dc6eec24dda99ca6c18))
- **ci:** change woorkflow config ([829e82a](https://github.com/Neovici/cfg/commit/829e82a81f005f27f797322068dae0f45b522960))
- the workflow wait the checks to start ([c349a7a](https://github.com/Neovici/cfg/commit/c349a7ac74e26e2f464ea491f83319b1a9107cde))
- use node 24 ([3052212](https://github.com/Neovici/cfg/commit/3052212cd3284ce0575a08e47b0cc0e98988d2ea))
- wait checks with gh ([45e69b5](https://github.com/Neovici/cfg/commit/45e69b5a9c319ff461f353ad22e9890530f31622))

## [2.5.1](https://github.com/Neovici/cfg/compare/v2.5.0...v2.5.1) (2025-08-07)

### Bug Fixes

- add workflow_call ([886a86b](https://github.com/Neovici/cfg/commit/886a86b7971748f211ccd50eb6695fa403b129a5))
- aprrove when semver-patch ([8d54f02](https://github.com/Neovici/cfg/commit/8d54f0296533ea250e8bc27a6108412d2240bd9c))
- automerge filename a short one ([8fd3fc0](https://github.com/Neovici/cfg/commit/8fd3fc03a72d3bb7cdf708e146626ea8dfec0ab2))
- **ci:** add new trigger ([9a0b74a](https://github.com/Neovici/cfg/commit/9a0b74a46afad4cb89b76a92545ac590c488732f))
- **ci:** automerge env ([287dc13](https://github.com/Neovici/cfg/commit/287dc133f3d429745daee571b250fb91fc003836))
- **ci:** automerge env ([7f58c91](https://github.com/Neovici/cfg/commit/7f58c91130f40dd1a4ed851bad3a72b3091ee2fc))
- **ci:** automerge version ([5895c3e](https://github.com/Neovici/cfg/commit/5895c3eb5220e7310cf09dc6eec24dda99ca6c18))
- **ci:** change woorkflow config ([829e82a](https://github.com/Neovici/cfg/commit/829e82a81f005f27f797322068dae0f45b522960))
- the workflow wait the checks to start ([c349a7a](https://github.com/Neovici/cfg/commit/c349a7ac74e26e2f464ea491f83319b1a9107cde))
- wait checks with gh ([45e69b5](https://github.com/Neovici/cfg/commit/45e69b5a9c319ff461f353ad22e9890530f31622))

## [2.5.1](https://github.com/Neovici/cfg/compare/v2.5.0...v2.5.1) (2025-08-05)

### Bug Fixes

- add workflow_call ([886a86b](https://github.com/Neovici/cfg/commit/886a86b7971748f211ccd50eb6695fa403b129a5))
- aprrove when semver-patch ([8d54f02](https://github.com/Neovici/cfg/commit/8d54f0296533ea250e8bc27a6108412d2240bd9c))
- automerge filename a short one ([8fd3fc0](https://github.com/Neovici/cfg/commit/8fd3fc03a72d3bb7cdf708e146626ea8dfec0ab2))
- **ci:** add new trigger ([9a0b74a](https://github.com/Neovici/cfg/commit/9a0b74a46afad4cb89b76a92545ac590c488732f))
- **ci:** automerge env ([287dc13](https://github.com/Neovici/cfg/commit/287dc133f3d429745daee571b250fb91fc003836))
- **ci:** automerge env ([7f58c91](https://github.com/Neovici/cfg/commit/7f58c91130f40dd1a4ed851bad3a72b3091ee2fc))
- **ci:** automerge version ([5895c3e](https://github.com/Neovici/cfg/commit/5895c3eb5220e7310cf09dc6eec24dda99ca6c18))
- **ci:** change woorkflow config ([829e82a](https://github.com/Neovici/cfg/commit/829e82a81f005f27f797322068dae0f45b522960))
- the workflow wait the checks to start ([c349a7a](https://github.com/Neovici/cfg/commit/c349a7ac74e26e2f464ea491f83319b1a9107cde))

## [2.5.1](https://github.com/Neovici/cfg/compare/v2.5.0...v2.5.1) (2025-08-04)

### Bug Fixes

- add workflow_call ([886a86b](https://github.com/Neovici/cfg/commit/886a86b7971748f211ccd50eb6695fa403b129a5))
- automerge filename a short one ([8fd3fc0](https://github.com/Neovici/cfg/commit/8fd3fc03a72d3bb7cdf708e146626ea8dfec0ab2))
- **ci:** add new trigger ([9a0b74a](https://github.com/Neovici/cfg/commit/9a0b74a46afad4cb89b76a92545ac590c488732f))
- **ci:** automerge env ([287dc13](https://github.com/Neovici/cfg/commit/287dc133f3d429745daee571b250fb91fc003836))
- **ci:** automerge env ([7f58c91](https://github.com/Neovici/cfg/commit/7f58c91130f40dd1a4ed851bad3a72b3091ee2fc))
- **ci:** automerge version ([5895c3e](https://github.com/Neovici/cfg/commit/5895c3eb5220e7310cf09dc6eec24dda99ca6c18))
- **ci:** change woorkflow config ([829e82a](https://github.com/Neovici/cfg/commit/829e82a81f005f27f797322068dae0f45b522960))
- the workflow wait the checks to start ([c349a7a](https://github.com/Neovici/cfg/commit/c349a7ac74e26e2f464ea491f83319b1a9107cde))

## [2.5.1](https://github.com/Neovici/cfg/compare/v2.5.0...v2.5.1) (2025-08-04)

### Bug Fixes

- add workflow_call ([886a86b](https://github.com/Neovici/cfg/commit/886a86b7971748f211ccd50eb6695fa403b129a5))
- automerge filename a short one ([8fd3fc0](https://github.com/Neovici/cfg/commit/8fd3fc03a72d3bb7cdf708e146626ea8dfec0ab2))
- **ci:** add new trigger ([9a0b74a](https://github.com/Neovici/cfg/commit/9a0b74a46afad4cb89b76a92545ac590c488732f))
- **ci:** automerge env ([287dc13](https://github.com/Neovici/cfg/commit/287dc133f3d429745daee571b250fb91fc003836))
- **ci:** automerge env ([7f58c91](https://github.com/Neovici/cfg/commit/7f58c91130f40dd1a4ed851bad3a72b3091ee2fc))
- **ci:** automerge version ([5895c3e](https://github.com/Neovici/cfg/commit/5895c3eb5220e7310cf09dc6eec24dda99ca6c18))
- **ci:** change woorkflow config ([829e82a](https://github.com/Neovici/cfg/commit/829e82a81f005f27f797322068dae0f45b522960))
- the workflow wait the checks to start ([c349a7a](https://github.com/Neovici/cfg/commit/c349a7ac74e26e2f464ea491f83319b1a9107cde))

## [2.5.1](https://github.com/Neovici/cfg/compare/v2.5.0...v2.5.1) (2025-08-03)

### Bug Fixes

- add workflow_call ([886a86b](https://github.com/Neovici/cfg/commit/886a86b7971748f211ccd50eb6695fa403b129a5))
- automerge filename a short one ([8fd3fc0](https://github.com/Neovici/cfg/commit/8fd3fc03a72d3bb7cdf708e146626ea8dfec0ab2))
- **ci:** add new trigger ([9a0b74a](https://github.com/Neovici/cfg/commit/9a0b74a46afad4cb89b76a92545ac590c488732f))
- **ci:** automerge env ([287dc13](https://github.com/Neovici/cfg/commit/287dc133f3d429745daee571b250fb91fc003836))
- **ci:** automerge env ([7f58c91](https://github.com/Neovici/cfg/commit/7f58c91130f40dd1a4ed851bad3a72b3091ee2fc))
- **ci:** automerge version ([5895c3e](https://github.com/Neovici/cfg/commit/5895c3eb5220e7310cf09dc6eec24dda99ca6c18))
- **ci:** change woorkflow config ([829e82a](https://github.com/Neovici/cfg/commit/829e82a81f005f27f797322068dae0f45b522960))

## [2.5.1](https://github.com/Neovici/cfg/compare/v2.5.0...v2.5.1) (2025-07-30)

### Bug Fixes

- add workflow_call ([886a86b](https://github.com/Neovici/cfg/commit/886a86b7971748f211ccd50eb6695fa403b129a5))
- automerge filename a short one ([8fd3fc0](https://github.com/Neovici/cfg/commit/8fd3fc03a72d3bb7cdf708e146626ea8dfec0ab2))
- **ci:** add new trigger ([9a0b74a](https://github.com/Neovici/cfg/commit/9a0b74a46afad4cb89b76a92545ac590c488732f))
- **ci:** automerge env ([287dc13](https://github.com/Neovici/cfg/commit/287dc133f3d429745daee571b250fb91fc003836))
- **ci:** automerge env ([7f58c91](https://github.com/Neovici/cfg/commit/7f58c91130f40dd1a4ed851bad3a72b3091ee2fc))
- **ci:** automerge version ([5895c3e](https://github.com/Neovici/cfg/commit/5895c3eb5220e7310cf09dc6eec24dda99ca6c18))
- **ci:** change woorkflow config ([829e82a](https://github.com/Neovici/cfg/commit/829e82a81f005f27f797322068dae0f45b522960))

## [2.5.1](https://github.com/Neovici/cfg/compare/v2.5.0...v2.5.1) (2025-07-27)

### Bug Fixes

- add workflow_call ([886a86b](https://github.com/Neovici/cfg/commit/886a86b7971748f211ccd50eb6695fa403b129a5))
- automerge filename a short one ([8fd3fc0](https://github.com/Neovici/cfg/commit/8fd3fc03a72d3bb7cdf708e146626ea8dfec0ab2))
- **ci:** add new trigger ([9a0b74a](https://github.com/Neovici/cfg/commit/9a0b74a46afad4cb89b76a92545ac590c488732f))
- **ci:** automerge env ([287dc13](https://github.com/Neovici/cfg/commit/287dc133f3d429745daee571b250fb91fc003836))
- **ci:** automerge env ([7f58c91](https://github.com/Neovici/cfg/commit/7f58c91130f40dd1a4ed851bad3a72b3091ee2fc))
- **ci:** automerge version ([5895c3e](https://github.com/Neovici/cfg/commit/5895c3eb5220e7310cf09dc6eec24dda99ca6c18))
- **ci:** change woorkflow config ([829e82a](https://github.com/Neovici/cfg/commit/829e82a81f005f27f797322068dae0f45b522960))

## [2.5.1](https://github.com/Neovici/cfg/compare/v2.5.0...v2.5.1) (2025-07-26)

### Bug Fixes

- add workflow_call ([886a86b](https://github.com/Neovici/cfg/commit/886a86b7971748f211ccd50eb6695fa403b129a5))
- automerge filename a short one ([8fd3fc0](https://github.com/Neovici/cfg/commit/8fd3fc03a72d3bb7cdf708e146626ea8dfec0ab2))
- **ci:** add new trigger ([9a0b74a](https://github.com/Neovici/cfg/commit/9a0b74a46afad4cb89b76a92545ac590c488732f))
- **ci:** automerge env ([287dc13](https://github.com/Neovici/cfg/commit/287dc133f3d429745daee571b250fb91fc003836))
- **ci:** automerge env ([7f58c91](https://github.com/Neovici/cfg/commit/7f58c91130f40dd1a4ed851bad3a72b3091ee2fc))
- **ci:** automerge version ([5895c3e](https://github.com/Neovici/cfg/commit/5895c3eb5220e7310cf09dc6eec24dda99ca6c18))

## [2.5.1](https://github.com/Neovici/cfg/compare/v2.5.0...v2.5.1) (2025-07-26)

### Bug Fixes

- add workflow_call ([886a86b](https://github.com/Neovici/cfg/commit/886a86b7971748f211ccd50eb6695fa403b129a5))
- automerge filename a short one ([8fd3fc0](https://github.com/Neovici/cfg/commit/8fd3fc03a72d3bb7cdf708e146626ea8dfec0ab2))
- **ci:** add new trigger ([9a0b74a](https://github.com/Neovici/cfg/commit/9a0b74a46afad4cb89b76a92545ac590c488732f))
- **ci:** automerge env ([287dc13](https://github.com/Neovici/cfg/commit/287dc133f3d429745daee571b250fb91fc003836))
- **ci:** automerge env ([7f58c91](https://github.com/Neovici/cfg/commit/7f58c91130f40dd1a4ed851bad3a72b3091ee2fc))

## [2.5.1](https://github.com/Neovici/cfg/compare/v2.5.0...v2.5.1) (2025-07-22)

### Bug Fixes

- add workflow_call ([886a86b](https://github.com/Neovici/cfg/commit/886a86b7971748f211ccd50eb6695fa403b129a5))
- automerge filename a short one ([8fd3fc0](https://github.com/Neovici/cfg/commit/8fd3fc03a72d3bb7cdf708e146626ea8dfec0ab2))
- **ci:** automerge env ([287dc13](https://github.com/Neovici/cfg/commit/287dc133f3d429745daee571b250fb91fc003836))
- **ci:** automerge env ([7f58c91](https://github.com/Neovici/cfg/commit/7f58c91130f40dd1a4ed851bad3a72b3091ee2fc))

## [2.5.1](https://github.com/Neovici/cfg/compare/v2.5.0...v2.5.1) (2025-07-22)

### Bug Fixes

- add workflow_call ([886a86b](https://github.com/Neovici/cfg/commit/886a86b7971748f211ccd50eb6695fa403b129a5))
- automerge filename a short one ([8fd3fc0](https://github.com/Neovici/cfg/commit/8fd3fc03a72d3bb7cdf708e146626ea8dfec0ab2))
- **ci:** automerge env ([7f58c91](https://github.com/Neovici/cfg/commit/7f58c91130f40dd1a4ed851bad3a72b3091ee2fc))

## [2.5.1](https://github.com/Neovici/cfg/compare/v2.5.0...v2.5.1) (2025-07-22)

### Bug Fixes

- add workflow_call ([886a86b](https://github.com/Neovici/cfg/commit/886a86b7971748f211ccd50eb6695fa403b129a5))
- automerge filename a short one ([8fd3fc0](https://github.com/Neovici/cfg/commit/8fd3fc03a72d3bb7cdf708e146626ea8dfec0ab2))

## [2.5.1](https://github.com/Neovici/cfg/compare/v2.5.0...v2.5.1) (2025-07-22)

### Bug Fixes

- automerge filename a short one ([8fd3fc0](https://github.com/Neovici/cfg/commit/8fd3fc03a72d3bb7cdf708e146626ea8dfec0ab2))

## [2.5.1](https://github.com/Neovici/cfg/compare/v2.5.0...v2.5.1) (2025-07-21)

### Bug Fixes

- automerge filename a short one ([8fd3fc0](https://github.com/Neovici/cfg/commit/8fd3fc03a72d3bb7cdf708e146626ea8dfec0ab2))

# [2.5.0](https://github.com/Neovici/cfg/compare/v2.4.0...v2.5.0) (2025-07-20)

### Features

- automerge worflow config ([03b6348](https://github.com/Neovici/cfg/commit/03b6348d8ee4e5b35927d9cecc032dbfa06547e2))

# [2.4.0](https://github.com/Neovici/cfg/compare/v2.3.0...v2.4.0) (2025-07-18)

### Features

- new workflow auto approve merge dependabot ([da572ce](https://github.com/Neovici/cfg/commit/da572ce084d5cfeff702955a341479ebde882896))

# [2.3.0](https://github.com/Neovici/cfg/compare/v2.2.1...v2.3.0) (2025-07-02)

### Features

- add more deps ([1fb1ad5](https://github.com/Neovici/cfg/commit/1fb1ad5d0903e5a1c5e5c3714987a175c5e4a260))

## [2.2.1](https://github.com/Neovici/cfg/compare/v2.2.0...v2.2.1) (2025-04-10)

### Bug Fixes

- **web:** firefox 135 cannot run tests in the same file in parallel ([09fb7ce](https://github.com/Neovici/cfg/commit/09fb7ce2e724b8e9b1be475cf9e24e2a6a232d63))

# [2.2.0](https://github.com/Neovici/cfg/compare/v2.1.0...v2.2.0) (2025-03-20)

### Features

- **lint:** update typescript rules ([230ba0f](https://github.com/Neovici/cfg/commit/230ba0f26da6b4b6b36f5ec61a69239fa59f471a))

# [2.1.0](https://github.com/Neovici/cfg/compare/v2.0.1...v2.1.0) (2025-02-07)

### Features

- **ci:** use node 22 ([d49c0cd](https://github.com/Neovici/cfg/commit/d49c0cd3bb3cecd5ced77a8c8241e1f5bd130ff3))

## [2.0.1](https://github.com/Neovici/cfg/compare/v2.0.0...v2.0.1) (2025-01-30)

### Bug Fixes

- update to node 22 ([5634338](https://github.com/Neovici/cfg/commit/5634338918e5be59bb0f7d95696b7e2c3dfa42ce))

# [2.0.0](https://github.com/Neovici/cfg/compare/v1.57.0...v2.0.0) (2025-01-17)

### Bug Fixes

- **eslint:** import typescript ([0afec3d](https://github.com/Neovici/cfg/commit/0afec3da189d11869fa09ca3086f69f041ddf1e5))

### Features

- **eslint/test:** mocha arrow function ([cd1c403](https://github.com/Neovici/cfg/commit/cd1c403b0519f6891ab9b5954571bb41c01a0c4c))
- **eslint/test:** update ([390ad97](https://github.com/Neovici/cfg/commit/390ad97de9e31d7f06331e536cc54eeab02f0449))
- **eslint/typescript:** upgrade config ([3e954aa](https://github.com/Neovici/cfg/commit/3e954aadc9c8723a7893f632e30b0199d55d72d6))
- **eslint:** update config ([fdf8d72](https://github.com/Neovici/cfg/commit/fdf8d722ed794a1db8673a8b566f06945dcff5b5))
- **prettier:** update test config ([2be4c25](https://github.com/Neovici/cfg/commit/2be4c25e292d6a9d15be1fb21df1b50fd8703628))
- update deps ([23f2b9b](https://github.com/Neovici/cfg/commit/23f2b9bf842b2d1cf73e2e7ed2234336aef521bf))
- update package ([a13a666](https://github.com/Neovici/cfg/commit/a13a66672238630b100f957df60bd7d24f85bc1b))
- update prettier ([4759f96](https://github.com/Neovici/cfg/commit/4759f9658bc51f25780f0e7c07277698d5b3b193))

### BREAKING CHANGES

- **eslint:** Update to eslint 9

# [1.57.0](https://github.com/Neovici/cfg/compare/v1.56.0...v1.57.0) (2024-08-28)

### Features

- update deps ([b8514f7](https://github.com/Neovici/cfg/commit/b8514f79f330d652d4688bf7a572d5c5de261eaf))

# [1.56.0](https://github.com/Neovici/cfg/compare/v1.55.0...v1.56.0) (2024-08-13)

### Features

- update deps ([ec6528c](https://github.com/Neovici/cfg/commit/ec6528ca73245c433835592d6349f37885ac2896))

# [1.55.0](https://github.com/Neovici/cfg/compare/v1.54.1...v1.55.0) (2024-06-17)

### Features

- **eslint:** allow missing return in jsdoc ([a21666c](https://github.com/Neovici/cfg/commit/a21666c1b8e926104eecc8e74952be2402fb43fb))

## [1.54.1](https://github.com/Neovici/cfg/compare/v1.54.0...v1.54.1) (2024-06-04)

### Bug Fixes

- **preview:** allow skipping import fixing ([144093f](https://github.com/Neovici/cfg/commit/144093f81e6f8aabb041faca0054ca4565f5ee60))

# [1.54.0](https://github.com/Neovici/cfg/compare/v1.53.0...v1.54.0) (2024-06-03)

### Features

- **deps:** update ([c395966](https://github.com/Neovici/cfg/commit/c395966c6f18e5e0db30df4344ce8e0d494a0cd9))

# [1.53.0](https://github.com/Neovici/cfg/compare/v1.52.0...v1.53.0) (2024-04-16)

### Features

- update deps ([d56ff12](https://github.com/Neovici/cfg/commit/d56ff1257eaf1531d77039800d9a001cb8ad70fd))

# [1.52.0](https://github.com/Neovici/cfg/compare/v1.51.0...v1.52.0) (2024-04-09)

### Features

- update deps ([e565041](https://github.com/Neovici/cfg/commit/e5650410f47cf3afa93697641159f7fe58b78f8a))

# [1.51.0](https://github.com/Neovici/cfg/compare/v1.50.0...v1.51.0) (2024-04-01)

### Features

- update dotnetShell ([1b9661d](https://github.com/Neovici/cfg/commit/1b9661d1b5340839b563a88bbf09bee05599ae41))

# [1.50.0](https://github.com/Neovici/cfg/compare/v1.49.0...v1.50.0) (2024-03-12)

### Features

- use node 20 ([75e8593](https://github.com/Neovici/cfg/commit/75e85937d8419d4f3d89db8b42343686a2862f5b))

# [1.49.0](https://github.com/Neovici/cfg/compare/v1.48.0...v1.49.0) (2024-03-06)

### Features

- update deps and workflow ([a08a632](https://github.com/Neovici/cfg/commit/a08a632c37d8d2e8e91a2f91764e3e222e3e148f))

# [1.48.0](https://github.com/Neovici/cfg/compare/v1.47.0...v1.48.0) (2024-02-23)

### Features

- update deps ([4995462](https://github.com/Neovici/cfg/commit/4995462ceb26d7fdb2581f4cf2c3f8dd3c250f61))
- update deps ([b06fcb9](https://github.com/Neovici/cfg/commit/b06fcb916c0cfed83573bb2e459c2eea464d3000))

# [1.47.0](https://github.com/Neovici/cfg/compare/v1.46.0...v1.47.0) (2024-01-19)

### Features

- **deps:** update ([6008e43](https://github.com/Neovici/cfg/commit/6008e43a83d1f9aab7f8d484f432402ce0faf3f9))

# [1.46.0](https://github.com/Neovici/cfg/compare/v1.45.0...v1.46.0) (2024-01-15)

### Features

- update deps ([c0544fe](https://github.com/Neovici/cfg/commit/c0544fe2c8158d82591cf412ccb244f45534e7fa))

# [1.45.0](https://github.com/Neovici/cfg/compare/v1.44.0...v1.45.0) (2024-01-13)

### Features

- update dedupe ([2b3ee38](https://github.com/Neovici/cfg/commit/2b3ee38cc61b708642fb65dd68586acb6aa37109))

# [1.44.0](https://github.com/Neovici/cfg/compare/v1.43.0...v1.44.0) (2023-12-08)

### Features

- update deps ([835d8f2](https://github.com/Neovici/cfg/commit/835d8f2f87cf9fd8207011b788ffbaec13b7e47d))

# [1.43.0](https://github.com/Neovici/cfg/compare/v1.42.0...v1.43.0) (2023-12-06)

### Features

- **perform:** test helper to use playwright commands in your tests ([81f798f](https://github.com/Neovici/cfg/commit/81f798f9b7e03a7a8773d5a2ca6f0b651fd4a25f))

# [1.42.0](https://github.com/Neovici/cfg/compare/v1.41.0...v1.42.0) (2023-11-15)

### Features

- **web/test-runner:** use same nodeResolve config ([dc3f1cc](https://github.com/Neovici/cfg/commit/dc3f1ccbf82fe8f26cd67a7df0670bead63ef1fc))

# [1.41.0](https://github.com/Neovici/cfg/compare/v1.40.0...v1.41.0) (2023-11-01)

### Features

- update deps ([cba3cd9](https://github.com/Neovici/cfg/commit/cba3cd941aef6da55763f1a49a33f8b4f454dcb0))

# [1.40.0](https://github.com/Neovici/cfg/compare/v1.39.0...v1.40.0) (2023-10-17)

### Features

- ability to run tests in headed browser ([635716a](https://github.com/Neovici/cfg/commit/635716ab554175bdbb5f389f9c9ad48c77536544))

# [1.39.0](https://github.com/Neovici/cfg/compare/v1.38.3...v1.39.0) (2023-10-09)

### Features

- **ci:** install playwright ([89ac2a7](https://github.com/Neovici/cfg/commit/89ac2a7c26cb582cacb9bb689fd16c34a5adc864))
- node 20 ([7d89666](https://github.com/Neovici/cfg/commit/7d89666d048329cbc46f97eed9e94292bfed2ddf))

## [1.38.3](https://github.com/Neovici/cfg/compare/v1.38.2...v1.38.3) (2023-08-09)

### Bug Fixes

- deps updates ([463eab0](https://github.com/Neovici/cfg/commit/463eab007980a0688845a8476ccd9cf681ba08c9))

## [1.38.2](https://github.com/Neovici/cfg/compare/v1.38.1...v1.38.2) (2023-07-24)

### Bug Fixes

- **flake:** correct bin path ([8e1a8ed](https://github.com/Neovici/cfg/commit/8e1a8edf554b6973e97f74bd060395deec10679d))

## [1.38.1](https://github.com/Neovici/cfg/compare/v1.38.0...v1.38.1) (2023-07-13)

### Bug Fixes

- **eslint:** warn any ([5106cf1](https://github.com/Neovici/cfg/commit/5106cf1a625989ca05395bf48a9c01873135bf6e))

# [1.38.0](https://github.com/Neovici/cfg/compare/v1.37.0...v1.38.0) (2023-07-13)

### Features

- **deps:** upgrade packages ([c6fda40](https://github.com/Neovici/cfg/commit/c6fda405094de840f1927d65ef98837b157613d7))

# [1.37.0](https://github.com/Neovici/cfg/compare/v1.36.0...v1.37.0) (2023-07-11)

### Features

- **deps:** update ([f896e1d](https://github.com/Neovici/cfg/commit/f896e1d4d353b1089d87f0679547172f702ec8c4))

# [1.36.0](https://github.com/Neovici/cfg/compare/v1.35.0...v1.36.0) (2023-06-28)

### Features

- add rollup config parts ([443dae0](https://github.com/Neovici/cfg/commit/443dae0a3de49ab04b658dc90069e9274bd321ba))

# [1.35.0](https://github.com/Neovici/cfg/compare/v1.34.0...v1.35.0) (2023-06-13)

### Features

- **deps:** upgrade ([2387729](https://github.com/Neovici/cfg/commit/23877293e77c1b4c2afa9b2cd0491ca2d778a89d))

# [1.34.0](https://github.com/Neovici/cfg/compare/v1.33.0...v1.34.0) (2023-04-28)

### Features

- upgrade web packages ([b18a14b](https://github.com/Neovici/cfg/commit/b18a14b3c558d0114fc748bca017eb136f4d771d))

# [1.33.0](https://github.com/Neovici/cfg/compare/v1.32.0...v1.33.0) (2023-03-31)

### Features

- **ci:** add story workflow ([977c3d6](https://github.com/Neovici/cfg/commit/977c3d668303edc6cc6fc74ee7a5b65a6f1e4393))

# [1.32.0](https://github.com/Neovici/cfg/compare/v1.31.0...v1.32.0) (2023-03-30)

### Features

- remove karma problem matcher ([52e9834](https://github.com/Neovici/cfg/commit/52e9834865f3e5202e78853eac6706143c9b2736))

# [1.31.0](https://github.com/Neovici/cfg/compare/v1.30.1...v1.31.0) (2023-03-30)

### Features

- **deps:** refresh ([fe5659e](https://github.com/Neovici/cfg/commit/fe5659e3127d649a14218a29bbf936ca38beecd2))

## [1.30.1](https://github.com/Neovici/cfg/compare/v1.30.0...v1.30.1) (2023-03-30)

### Bug Fixes

- cache npm ([58d91ef](https://github.com/Neovici/cfg/commit/58d91efde81526a670b521f770b5df7aaafe9dcb))

# [1.30.0](https://github.com/Neovici/cfg/compare/v1.29.0...v1.30.0) (2023-03-30)

### Bug Fixes

- **ci:** typo in build ([600d964](https://github.com/Neovici/cfg/commit/600d964efb206ff9c1d15060b766ec2c40264bcf))
- relative path to workflow ([6c40401](https://github.com/Neovici/cfg/commit/6c4040140fbd18063ec5da8aeef5c7c5e7a3729f))

### Features

- build ([e464027](https://github.com/Neovici/cfg/commit/e464027447a91658696415088faeb16f7687e03b))
- call workflow ([aa10137](https://github.com/Neovici/cfg/commit/aa10137a86a1fa76376df30bb4eff815fde06d85))
- **ci:** add lint script ([88e589a](https://github.com/Neovici/cfg/commit/88e589a797cc463d2827679c94a167ebb624b3f5))
- **ci:** adjust forge workflow ([fad20b4](https://github.com/Neovici/cfg/commit/fad20b4c1f88784e0411c8af5cf5c46f8ad25293))
- **ci:** implement reusable workflow ([09b9a9d](https://github.com/Neovici/cfg/commit/09b9a9d9eeecdb98a6cc11d2e6c2b2500bfe7a24))

# [1.29.0](https://github.com/Neovici/cfg/compare/v1.28.0...v1.29.0) (2023-03-27)

### Features

- **deps:** upgrade ([1660547](https://github.com/Neovici/cfg/commit/1660547a39e50e4911b71a2da5f15cd6fdb0370a))

# [1.28.0](https://github.com/Neovici/cfg/compare/v1.27.0...v1.28.0) (2023-03-16)

### Features

- latest TS ([1f13e95](https://github.com/Neovici/cfg/commit/1f13e95cf3c89bf6b76f999b3bc9b0fa731aab47))

# [1.27.0](https://github.com/Neovici/cfg/compare/v1.26.0...v1.27.0) (2023-02-21)

### Features

- **deps:** adjust ts dep ([efee9df](https://github.com/Neovici/cfg/commit/efee9df262604aecd29065aa3bae72b5ea2ac7d3))

# [1.26.0](https://github.com/Neovici/cfg/compare/v1.25.0...v1.26.0) (2023-02-21)

### Features

- adjust workflow ([d12fec0](https://github.com/Neovici/cfg/commit/d12fec0ad0a081c95dad64ac13ffa28863a3977f))
- beta ts ([989dd2d](https://github.com/Neovici/cfg/commit/989dd2d59b10460f043509a9467b4f08a2f4e129))
- support beta/dev typescript ([b45d827](https://github.com/Neovici/cfg/commit/b45d8270ced199a3db14f6114665367496cbdd80))
- update ts dep ([37e00ad](https://github.com/Neovici/cfg/commit/37e00ad4df3e918fbcb623106943954663bb0290))

# [1.26.0-beta.3](https://github.com/Neovici/cfg/compare/v1.26.0-beta.2...v1.26.0-beta.3) (2023-02-21)

### Features

- beta ts ([989dd2d](https://github.com/Neovici/cfg/commit/989dd2d59b10460f043509a9467b4f08a2f4e129))

# [1.26.0-beta.2](https://github.com/Neovici/cfg/compare/v1.26.0-beta.1...v1.26.0-beta.2) (2023-02-21)

### Features

- update ts dep ([37e00ad](https://github.com/Neovici/cfg/commit/37e00ad4df3e918fbcb623106943954663bb0290))

# [1.26.0-beta.1](https://github.com/Neovici/cfg/compare/v1.25.0...v1.26.0-beta.1) (2023-02-21)

### Features

- adjust workflow ([d12fec0](https://github.com/Neovici/cfg/commit/d12fec0ad0a081c95dad64ac13ffa28863a3977f))
- support beta/dev typescript ([b45d827](https://github.com/Neovici/cfg/commit/b45d8270ced199a3db14f6114665367496cbdd80))

# [1.25.0](https://github.com/Neovici/cfg/compare/v1.24.0...v1.25.0) (2023-02-02)

### Features

- update deps ([7523243](https://github.com/Neovici/cfg/commit/7523243e69dc036faeba76c8e717e9d05191330d))
- update workflow ([97f9634](https://github.com/Neovici/cfg/commit/97f9634ee36bbbe17fe459bdf09ff66b790c904b))

# [1.24.0](https://github.com/Neovici/cfg/compare/v1.23.1...v1.24.0) (2023-01-31)

### Features

- update node to v19 ([60fe000](https://github.com/Neovici/cfg/commit/60fe0000ff0578e366ea2d3ba18f68b4f17a7ac7))

## [1.23.1](https://github.com/Neovici/cfg/compare/v1.23.0...v1.23.1) (2023-01-23)

### Bug Fixes

- **nix:** add bc ([3591fa3](https://github.com/Neovici/cfg/commit/3591fa3578f6ef3c9717407d361a5a0afea8db1f))

# [1.23.0](https://github.com/Neovici/cfg/compare/v1.22.1...v1.23.0) (2023-01-23)

### Features

- **nix:** add ripgrep ([877508a](https://github.com/Neovici/cfg/commit/877508a41c82fc4f931168a00074229abacdd19e))

## [1.22.1](https://github.com/Neovici/cfg/compare/v1.22.0...v1.22.1) (2023-01-10)

### Bug Fixes

- **nix:** use python3 ([56c7344](https://github.com/Neovici/cfg/commit/56c7344f6a7828b4d6d48f07b62d527444e02b01))

# [1.22.0](https://github.com/Neovici/cfg/compare/v1.21.0...v1.22.0) (2022-12-28)

### Features

- **web-dev-server:** don't automatically open browser ([53e0ec6](https://github.com/Neovici/cfg/commit/53e0ec6b32fa10b53f85f3f715198720a27cf058))

# [1.21.0](https://github.com/Neovici/cfg/compare/v1.20.1...v1.21.0) (2022-11-24)

### Features

- **eslint:** disable func-style in TS ([2aa103d](https://github.com/Neovici/cfg/commit/2aa103dbea4a357090b5bc0e91c040757e5d0172))

## [1.20.1](https://github.com/Neovici/cfg/compare/v1.20.0...v1.20.1) (2022-11-22)

### Bug Fixes

- **deps:** update ([a5703b1](https://github.com/Neovici/cfg/commit/a5703b16d80417eb1df386f197d26508427af8b0))

# [1.20.0](https://github.com/Neovici/cfg/compare/v1.19.0...v1.20.0) (2022-11-17)

### Features

- **eslint/typescript:** disable new-cap rule for TS ([507fd95](https://github.com/Neovici/cfg/commit/507fd95b6b6236386254cc16eb6ab7dc34e3cccf))

# [1.19.0](https://github.com/Neovici/cfg/compare/v1.18.1...v1.19.0) (2022-11-17)

### Features

- update deps ([d7b4931](https://github.com/Neovici/cfg/commit/d7b49316fa8b3616f8e0c92d54f27627c26b771c))

## [1.18.1](https://github.com/Neovici/cfg/compare/v1.18.0...v1.18.1) (2022-11-15)

### Bug Fixes

- don't warn on export default ([7d56c48](https://github.com/Neovici/cfg/commit/7d56c4819dde6ce3ac2d79ff68b553f39df2d470))

# [1.18.0](https://github.com/Neovici/cfg/compare/v1.17.3...v1.18.0) (2022-10-12)

### Features

- relax some annoying style rules ([b6a945a](https://github.com/Neovici/cfg/commit/b6a945aa4a821de678af07a25e96b3c688f325de))

## [1.17.3](https://github.com/Neovici/cfg/compare/v1.17.2...v1.17.3) (2022-10-05)

### Bug Fixes

- **eslint:** disable import/group-exports in typescript ([4265650](https://github.com/Neovici/cfg/commit/42656509a3f8c7b2a33a02194b0e0904b5b619f8))

## [1.17.2](https://github.com/Neovici/cfg/compare/v1.17.1...v1.17.2) (2022-10-05)

### Bug Fixes

- **deps:** update ([085504d](https://github.com/Neovici/cfg/commit/085504dd2328df2ec67fbf906bcb1f9e17731e8a))

## [1.17.1](https://github.com/Neovici/cfg/compare/v1.17.0...v1.17.1) (2022-08-29)

### Bug Fixes

- upgrade deps ([a2d8a1f](https://github.com/Neovici/cfg/commit/a2d8a1fcd3504f43bf212763f98c79a944feced3))

# [1.17.0](https://github.com/Neovici/cfg/compare/v1.16.0...v1.17.0) (2022-07-19)

### Features

- update deps ([8d7d7b9](https://github.com/Neovici/cfg/commit/8d7d7b97bb7fd49a277a8e021e8bbc0f2b75e48e))

# [1.16.0](https://github.com/Neovici/cfg/compare/v1.15.4...v1.16.0) (2022-06-23)

### Features

- **typescript:** support imports from js ([211bd77](https://github.com/Neovici/cfg/commit/211bd7772f144cc526047a07c407ee359b482c46))

## [1.15.4](https://github.com/Neovici/cfg/compare/v1.15.3...v1.15.4) (2022-06-23)

### Bug Fixes

- deps update ([f83d412](https://github.com/Neovici/cfg/commit/f83d4129db91abbd3b23955f1f76941bd5c24c32))
- **deps:** add @web/dev-server ([59d90dd](https://github.com/Neovici/cfg/commit/59d90dda9e059da3d8cb16fbecfed512ca2a55c8))

## [1.15.3](https://github.com/Neovici/cfg/compare/v1.15.2...v1.15.3) (2022-06-23)

### Bug Fixes

- **deps:** upgrade node & npm ([8aeef8e](https://github.com/Neovici/cfg/commit/8aeef8e6c93361ee892e2b557e05f17d760dff1c))

## [1.15.2](https://github.com/Neovici/cfg/compare/v1.15.1...v1.15.2) (2022-06-07)

### Bug Fixes

- eslint test override fix ([1944342](https://github.com/Neovici/cfg/commit/19443429cad5487c54fd891f6540c2a8527cc9cd))

## [1.15.1](https://github.com/Neovici/cfg/compare/v1.15.0...v1.15.1) (2022-05-30)

### Bug Fixes

- **esbuild:** no transform by default ([f6ab74a](https://github.com/Neovici/cfg/commit/f6ab74aeb9ef5dd413e52db27948288f3f8e9639))

# [1.15.0](https://github.com/Neovici/cfg/compare/v1.14.0...v1.15.0) (2022-05-29)

### Bug Fixes

- **eslint:** support \*.test.ts files ([7bbad38](https://github.com/Neovici/cfg/commit/7bbad38d172680239a8c4c9b03dc60119843c4b0))
- remove storybook ([30cf91c](https://github.com/Neovici/cfg/commit/30cf91c9d8afea5c0ceb0e10fe89fd7c21e5872d))
- storybook ([d5ac4cf](https://github.com/Neovici/cfg/commit/d5ac4cf2ab5b412261247e4d5cd3d9e1c078b15c))
- **web/test-runner:** ts support ([7169c6e](https://github.com/Neovici/cfg/commit/7169c6eda65a9364ae90c20f39d6113e62a77ce5))

### Features

- **web/dev-server:** add support ([0f0a3cf](https://github.com/Neovici/cfg/commit/0f0a3cf98fed5a84444fb73f2e30d6d6f26cf0d8))

# [1.14.0](https://github.com/Neovici/cfg/compare/v1.13.2...v1.14.0) (2022-05-27)

### Features

- add typescript support ([c32b2d1](https://github.com/Neovici/cfg/commit/c32b2d1f13e27093ba91d3e11224c04fef658de1))

## [1.13.2](https://github.com/Neovici/cfg/compare/v1.13.1...v1.13.2) (2022-05-20)

### Bug Fixes

- **deps:** update ([2cde5ee](https://github.com/Neovici/cfg/commit/2cde5eeeae9a3284cc164302c4ea6c15c145b78c))

## [1.13.1](https://github.com/Neovici/cfg/compare/v1.13.0...v1.13.1) (2022-03-31)

### Bug Fixes

- update deps ([392abea](https://github.com/Neovici/cfg/commit/392abea8e5891575756ea6446fd9c78f1bdf14bd))

# [1.13.0](https://github.com/Neovici/cfg/compare/v1.12.2...v1.13.0) (2022-03-01)

### Bug Fixes

- **chore:** lint ([3c5285a](https://github.com/Neovici/cfg/commit/3c5285a782f9cf6f8bcae6e137245501ddb20ec6))

### Features

- **eslint:** remove custom resolver ([2d519ac](https://github.com/Neovici/cfg/commit/2d519ac6cee784e912c4006c0f0cf38991d22413))

## [1.12.2](https://github.com/Neovici/cfg/compare/v1.12.1...v1.12.2) (2022-03-01)

### Bug Fixes

- **node-enhanced:** fix ([41281ad](https://github.com/Neovici/cfg/commit/41281add49c22cf14d241ba73c92ad82d9d696f6))

## [1.12.1](https://github.com/Neovici/cfg/compare/v1.12.0...v1.12.1) (2022-03-01)

### Bug Fixes

- **eslint:** import node-enhanced correctly ([41a9257](https://github.com/Neovici/cfg/commit/41a9257260e8b81bd409a6fce488e7b7cc8e194a))

# [1.12.0](https://github.com/Neovici/cfg/compare/v1.11.1...v1.12.0) (2022-03-01)

### Features

- **eslint:** add node-enhanced resolver ([5f2db9f](https://github.com/Neovici/cfg/commit/5f2db9f063bcea053231844dabdf6c5efcb96966))
- **eslint:** subpath imports ([f1ace62](https://github.com/Neovici/cfg/commit/f1ace62c90a5d4ae1c38a0cbcde35ac341b1e13c))

## [1.11.1](https://github.com/Neovici/cfg/compare/v1.11.0...v1.11.1) (2022-03-01)

### Bug Fixes

- **eslint:** add aliases support ([6e9ce52](https://github.com/Neovici/cfg/commit/6e9ce529b0165ca538137d3aefb17648fb3fe9cf))

# [1.11.0](https://github.com/Neovici/cfg/compare/v1.10.0...v1.11.0) (2022-03-01)

### Features

- test runner mjs config ([086da3d](https://github.com/Neovici/cfg/commit/086da3d97caf8710b607980e0b0c40660cf4f744))

# [1.10.0](https://github.com/Neovici/cfg/compare/v1.9.0...v1.10.0) (2022-03-01)

### Features

- rename test runner config ([a0bc61f](https://github.com/Neovici/cfg/commit/a0bc61f6e6ab6c846315798bd3a11c86298ec1ff))

# [1.9.0](https://github.com/Neovici/cfg/compare/v1.8.2...v1.9.0) (2022-03-01)

### Features

- update deps ([d767491](https://github.com/Neovici/cfg/commit/d767491db0fdcea4d7c351b01a29951ee11fd3b2))

## [1.8.2](https://github.com/Neovici/cfg/compare/v1.8.1...v1.8.2) (2022-03-01)

### Bug Fixes

- export mjs files in web ([69445f9](https://github.com/Neovici/cfg/commit/69445f91f05cb06940d912d42d28670140e0f485))

## [1.8.1](https://github.com/Neovici/cfg/compare/v1.8.0...v1.8.1) (2022-03-01)

### Bug Fixes

- export web files ([9bda421](https://github.com/Neovici/cfg/commit/9bda42164f83e31059e80e66c736d1f6b06408e2))

# [1.8.0](https://github.com/Neovici/cfg/compare/v1.7.1...v1.8.0) (2022-03-01)

### Bug Fixes

- update test-runner config ([9f4249f](https://github.com/Neovici/cfg/commit/9f4249fc9589b2982ff170304de9d10cdd1d115b))

### Features

- unit test config with playwright ([aab8a72](https://github.com/Neovici/cfg/commit/aab8a72049b7ffb82473ef9ca93a2c307bc07789))

## [1.7.1](https://github.com/Neovici/cfg/compare/v1.7.0...v1.7.1) (2022-02-28)

### Bug Fixes

- update deps ([73575ce](https://github.com/Neovici/cfg/commit/73575ce943a5d4ac9030a8e63ef0174dce650433))

# [1.7.0](https://github.com/Neovici/cfg/compare/v1.6.0...v1.7.0) (2022-02-21)

### Features

- **deps:** upgrade ([21f78dc](https://github.com/Neovici/cfg/commit/21f78dca28ef07482973034c41a383314180e2e8))

# [1.6.0](https://github.com/Neovici/cfg/compare/v1.5.0...v1.6.0) (2022-02-21)

### Features

- **eslint:** disable prettier conflicting rules ([238d07b](https://github.com/Neovici/cfg/commit/238d07bd5f04f545640dcbb44585a51c2eb73e0c))

# [1.5.0](https://github.com/Neovici/cfg/compare/v1.4.0...v1.5.0) (2022-02-21)

### Features

- integrate prettier and eslint ([910d609](https://github.com/Neovici/cfg/commit/910d609964bc3f1bd4a8b4b15e7e1b9bed2b8019))

# [1.4.0](https://github.com/Neovici/cfg/compare/v1.3.0...v1.4.0) (2022-02-21)

### Features

- **prettier:** config ([1b9dd01](https://github.com/Neovici/cfg/commit/1b9dd01964d4efb9572796acbde120a013c92246))

# [1.3.0](https://github.com/Neovici/cfg/compare/v1.2.0...v1.3.0) (2022-02-21)

### Features

- **prettier:** init ([76b5d4a](https://github.com/Neovici/cfg/commit/76b5d4ae972908c47ed7568c358435beb97cabdb))

# [1.2.0](https://github.com/Neovici/cfg/compare/v1.1.0...v1.2.0) (2022-02-21)

### Features

- **eslint:** refactor config ([3c3ac34](https://github.com/Neovici/cfg/commit/3c3ac349dc37db693538b2d5e7b841c0e2281c88))

# [1.1.0](https://github.com/Neovici/cfg/compare/v1.0.1...v1.1.0) (2022-02-21)

### Bug Fixes

- **eslint:** test config ([ac8646c](https://github.com/Neovici/cfg/commit/ac8646c1f336b5dff55abc15cffce4d9b7bfbc70))

### Features

- **eslint:** add test config override ([830fb50](https://github.com/Neovici/cfg/commit/830fb5061962353e269a55b2a89b0d4a5abfa3e3))
- **eslint:** move config ([4245362](https://github.com/Neovici/cfg/commit/42453620a85e334eb4181f2e46ebfb3bb67ee476))

## [1.0.1](https://github.com/Neovici/cfg/compare/v1.0.0...v1.0.1) (2022-02-21)

### Bug Fixes

- package updates ([6fdc3b8](https://github.com/Neovici/cfg/commit/6fdc3b86aaa8146125991cf3a65f7b68bfe38033))

# 1.0.0 (2022-02-21)

### Bug Fixes

- add git and git completions ([512a527](https://github.com/Neovici/cfg/commit/512a527ab68b4906893a1c4ef264909d7786e47c))
- add python ([6e44fa2](https://github.com/Neovici/cfg/commit/6e44fa2aaa21ca2151b6d814fea9d7556bfa1d96))
- correct node version ([4d729fd](https://github.com/Neovici/cfg/commit/4d729fdc45bf4a69dc5fe6afaf246b60c65dc109))
- correct workflows path ([e0b00a5](https://github.com/Neovici/cfg/commit/e0b00a5b9abf64978353c94d8b797e3733a09f80))
- nix flake data dirs ([69d1b99](https://github.com/Neovici/cfg/commit/69d1b9924d9768f5a2cfbaaecadec134e76fe51c))
- **shell:** use bashInteractive in shell ([5707e6b](https://github.com/Neovici/cfg/commit/5707e6b2a58874424f0edb352032fa5b4be66e62))
- u ([5e06c43](https://github.com/Neovici/cfg/commit/5e06c43f6c3d84270e924e7fcbd3cd809e56693f))

### Features

- adds acceptanceEnv ([285280c](https://github.com/Neovici/cfg/commit/285280c54e4bca39085411feff9021e32d1a0bca))
- **androidShell:** declarative android sdk ([1d992af](https://github.com/Neovici/cfg/commit/1d992af1099a7c7ecd0b651820daf53d921d9d2b))
- **androidShell:** impl ([d6b2e3f](https://github.com/Neovici/cfg/commit/d6b2e3f9d8e2e4d74163be9b548db6d86c253534))
- **eslint:** init from eslint-config ([237c7a8](https://github.com/Neovici/cfg/commit/237c7a8e80b2e9deb9e5bbc79073f4b904b97b65))
- initial shells ([7033bb1](https://github.com/Neovici/cfg/commit/7033bb1ba1698ae5662616bab8bfc4dce4e979d0))
- npm v7 ([8ed793c](https://github.com/Neovici/cfg/commit/8ed793c613cd2aed442675bad9df35cfd32751f8))
- **patch-playwright:** implement patch-playwright utility ([0e166de](https://github.com/Neovici/cfg/commit/0e166de1dd65955474bc4ca91bd89061b374cbb6))
