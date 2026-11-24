# Development

```bash
npm test             # engine type check (mypy) and tests, interface type check and unit tests
npm run test:e2e     # end-to-end tests in the browser (needs Google Chrome)
```

The engine suite runs every lesson's solution against its own check and makes sure the starter code does not pass. Independent physics tests recompute the results of each track.

The browser build has its own end-to-end suite, run in Chromium, Firefox, WebKit and two phone profiles: `npm --prefix app run e2e:browser`.

Every lesson reference points to a page someone checked; the list is in [docs/verified-references.md](https://github.com/orlandomotapires/ket-lab/blob/main/docs/verified-references.md). Notable changes go in [CHANGELOG.md](https://github.com/orlandomotapires/ket-lab/blob/main/CHANGELOG.md).

Branches merge into `developer`, and `developer` into `main`. CI runs only on those two (a push or a merge), not on other branches or pull requests, so run the tests above before you merge. What it checks, and how a release is made, is on [[CI and releases]].
