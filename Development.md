# Development

```bash
npm test             # engine tests and the interface's type check and unit tests
npm run test:e2e     # end-to-end tests in the browser (needs Google Chrome)
```

The engine suite runs every lesson's solution against its own check and makes sure the starter code does not pass. Independent physics tests recompute the results of each track.

The browser build has its own end-to-end suite, run in Chromium, Firefox, WebKit and two phone profiles: `npm --prefix app run e2e:browser`.

Every lesson reference points to a page someone checked; the list is in [docs/verified-references.md](https://github.com/orlandomotapires/quantum_learning_plataform/blob/main/docs/verified-references.md). Notable changes go in [CHANGELOG.md](https://github.com/orlandomotapires/quantum_learning_plataform/blob/main/CHANGELOG.md).
