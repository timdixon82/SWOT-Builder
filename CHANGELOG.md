# Changelog

## [1.1.4](https://github.com/timdixon82/SWOT-Builder/compare/v1.1.3...v1.1.4) (2026-12-06)


### Bug Fixes

* **deps:** move stylelint and stylelint-config-standard to 18.1.0 and 41.1.0 together ([a745c25](https://github.com/timdixon82/SWOT-Builder/commit/a745c259ddbde0c3921ef1e7c347a70d2f26525e))
* **deps:** override minimatch to ^11.0.1 to clear Dependabot alert 118 ([#77](https://github.com/timdixon82/SWOT-Builder/issues/77)) ([bac9871](https://github.com/timdixon82/SWOT-Builder/commit/bac9871a47713b0f8cd2e5102ef54da50023e9f5))
* **deps:** stylelint 18.1.0 with stylelint-config-standard 41.1.0 ([1472dbc](https://github.com/timdixon82/SWOT-Builder/commit/1472dbc8f23c324ff214281f4483ed519530fba7))

## [1.1.3](https://github.com/timdixon82/SWOT-Builder/compare/v1.1.2...v1.1.3) (2026-11-02)


### Bug Fixes

* dark-mode swatch contrast and tweak-panel field labelling ([2a444a5](https://github.com/timdixon82/SWOT-Builder/commit/2a444a5ab42ecb35de91fa268d7b81285c08ad1b))
* make tweak-panel field id generation collision-safe ([e8ce0d5](https://github.com/timdixon82/SWOT-Builder/commit/e8ce0d56fff76bafd4217b6fa87be4cdbac0b6c4))
* restore deploy.yml ALLOW-list for SWOT Builder's root-level layout ([#54](https://github.com/timdixon82/SWOT-Builder/issues/54)) ([b27caa8](https://github.com/timdixon82/SWOT-Builder/commit/b27caa859cd8687282452a4909a1832027d0ebb3))

## [1.1.2](https://github.com/timdixon82/SWOT-Builder/compare/v1.1.1...v1.1.2) (2026-07-23)


### Bug Fixes

* bump fast-uri to patch high-severity advisory ([#50](https://github.com/timdixon82/SWOT-Builder/issues/50)) ([34d033e](https://github.com/timdixon82/SWOT-Builder/commit/34d033eac732f6a32a44ce106c698e8f89c73620))

## [1.1.1](https://github.com/timdixon82/SWOT-Builder/compare/v1.1.0...v1.1.1) (2026-07-16)


### Bug Fixes

* add dependabot cooldown block to satisfy semgrep dependabot-missing-cooldown rule ([#40](https://github.com/timdixon82/SWOT-Builder/issues/40)) ([fe50a23](https://github.com/timdixon82/SWOT-Builder/commit/fe50a23953f75115de00b769fc894076db773b74))
* **security:** validate e.origin in tweaks-panel onmessage listener ([16a040d](https://github.com/timdixon82/SWOT-Builder/commit/16a040d61b1cb671002ca39a7becf48f7ada1b4b))
* **security:** validate e.origin in tweaks-panel onmessage listener ([003080a](https://github.com/timdixon82/SWOT-Builder/commit/003080a4637bbc2538c00d47708c7732e2c40bdf))

## [1.1.0](https://github.com/timdixon82/SWOT-Builder/compare/v1.0.0...v1.1.0) (2026-05-31)


### Features

* **029:** AI status clarity and download progress feedback ([83cf3f0](https://github.com/timdixon82/SWOT-Builder/commit/83cf3f0017519d2707f6edbafae0ceef3a8caa63))
* AI status clarity and download progress feedback ([045bbe7](https://github.com/timdixon82/SWOT-Builder/commit/045bbe778bfd1d0b0a7c3715287c8f1316d28186))
* AI status clarity and download progress feedback ([#18](https://github.com/timdixon82/SWOT-Builder/issues/18)) ([045bbe7](https://github.com/timdixon82/SWOT-Builder/commit/045bbe778bfd1d0b0a7c3715287c8f1316d28186))
* **scripts:** add next-q.sh for session Q-number display ([7c33fb6](https://github.com/timdixon82/SWOT-Builder/commit/7c33fb667536a775fa1431bb9953c1f35a7f7db7))
* **scripts:** add next-q.sh so session-start displays the next Q-number ([83d5d64](https://github.com/timdixon82/SWOT-Builder/commit/83d5d647cea1cd6f683fda292f549e72500a411c))


### Bug Fixes

* **a11y:** fix Group 1 critical accessibility findings (C-01, C-05, C-06, C-07, H-06) ([74d59bd](https://github.com/timdixon82/SWOT-Builder/commit/74d59bd2de50a3dea65d646ddac25f271d25979b))
* **a11y:** fix Group 3 accessibility findings (H-01–H-03, H-07, M-02, M-03, M-06, L-01–L-04); 0 lint warnings ([00799cd](https://github.com/timdixon82/SWOT-Builder/commit/00799cdc599122504b0383595d6534322b66d8b6))
* **a11y:** fix Group 3 accessibility findings (H-01–H-03, H-07, M-02, M-03, M-06, L-01–L-04); 0 lint warnings ([00799cd](https://github.com/timdixon82/SWOT-Builder/commit/00799cdc599122504b0383595d6534322b66d8b6))
* **a11y:** fix Group 3 accessibility findings (H-01, H-02, H-03, H-07, M-02, M-03, M-06, L-01 to L-04) ([c3fa69e](https://github.com/timdixon82/SWOT-Builder/commit/c3fa69ea76e29ed6f5a8180c5428c65a9914db52))
* **a11y:** Phase 2 Group 1 critical accessibility fixes ([770f546](https://github.com/timdixon82/SWOT-Builder/commit/770f546d718dc02601c419b106c6b6f64c9cd35d))
* **a11y:** Phase 2 Group 1 critical accessibility fixes ([770f546](https://github.com/timdixon82/SWOT-Builder/commit/770f546d718dc02601c419b106c6b6f64c9cd35d))
* **a11y:** Phase 2 Group 2 accessibility fixes (C-02, C-03, C-04, H-04, H-05, H-08, M-01, M-05) ([09c4e6b](https://github.com/timdixon82/SWOT-Builder/commit/09c4e6b96a4473a8f063e47784d08c82cb55682f))
* **a11y:** rework H-01 selector and H-02 contrast per Carol review ([ff8f813](https://github.com/timdixon82/SWOT-Builder/commit/ff8f813a04dcd664bac9e35765e89e48829be201))
* add 'self' to CSP connect-src so Babel can load JSX source files ([#13](https://github.com/timdixon82/SWOT-Builder/issues/13)) ([3535146](https://github.com/timdixon82/SWOT-Builder/commit/35351467c728c224751f5bac8e6a6cc6182d8201))
* AIBadge em dash and clear progressText on ready ([b606ff8](https://github.com/timdixon82/SWOT-Builder/commit/b606ff898e411db53e27361edbbfb62e59e9561c))
* AIBadge em dash and clear progressText on ready ([31ed84c](https://github.com/timdixon82/SWOT-Builder/commit/31ed84c594d99fc13d6cb23565ed0b8caf61b37f))
* AIBadge em dash and clear progressText on ready ([#19](https://github.com/timdixon82/SWOT-Builder/issues/19)) ([b606ff8](https://github.com/timdixon82/SWOT-Builder/commit/b606ff898e411db53e27361edbbfb62e59e9561c))
* always require download consent (Q27B) and wire coach-tone into AI (Q30A) ([ef01f51](https://github.com/timdixon82/SWOT-Builder/commit/ef01f51209e9c3b4b496d652df7ec321d8dc6a2c))
* always require download consent (Q27B) and wire coach-tone into AI (Q30A) ([410658a](https://github.com/timdixon82/SWOT-Builder/commit/410658ade660187c8a392558a7b83bf5cf471c92))
* always require download consent (Q27B) and wire coach-tone into AI (Q30A) ([#20](https://github.com/timdixon82/SWOT-Builder/issues/20)) ([ef01f51](https://github.com/timdixon82/SWOT-Builder/commit/ef01f51209e9c3b4b496d652df7ec321d8dc6a2c))
* **ci:** align accessibility workflow to team standard pattern ([d7e754a](https://github.com/timdixon82/SWOT-Builder/commit/d7e754af7db489ca09077b26ec9661187eece996))
* **ci:** export BDM chromedriver to GITHUB_PATH so axe-core finds it before system driver ([14c9298](https://github.com/timdixon82/SWOT-Builder/commit/14c9298cdb89370771a563b7a0122c7e2638d94f))
* **ci:** install Chrome via Puppeteer cache for Pa11y (runner Chrome 148 update) ([c9c6987](https://github.com/timdixon82/SWOT-Builder/commit/c9c6987f9e766692346c8fac80c233bee5699089))
* **ci:** replace BDM with Chrome for Testing CDN for axe ChromeDriver ([#9](https://github.com/timdixon82/SWOT-Builder/issues/9)) ([64c6d1d](https://github.com/timdixon82/SWOT-Builder/commit/64c6d1df7f47e9a4e396b3e3baec184330627f73))
* **ci:** resolve Pa11y Chrome path via jq-generated CI config (avoids Puppeteer cache drift) ([490fb32](https://github.com/timdixon82/SWOT-Builder/commit/490fb3267e901c32c0c8939c52e6b76d3e370113))
* **ci:** restore browser-driver-manager for axe ChromeDriver; Pa11y uses system Chrome via jq config ([023bb30](https://github.com/timdixon82/SWOT-Builder/commit/023bb309db175e3b8c52e21d3afa17b0b93726db))
* **ci:** restore jq Chrome path for Pa11y; browser-driver-manager handles axe ChromeDriver ([a8bfa88](https://github.com/timdixon82/SWOT-Builder/commit/a8bfa883c60d6c8659e1e07a9094574f9652664b))
* **ci:** use system Chrome path for Pa11y to avoid Puppeteer cache version drift ([f626691](https://github.com/timdixon82/SWOT-Builder/commit/f626691881105fda7f636faede690fa20b1dcd29))
* **lint:** resolve all 36 ESLint warnings; add AIBadge arrow-key navigation ([4944cbf](https://github.com/timdixon82/SWOT-Builder/commit/4944cbff982f8dfdd670a88303e1dcd263ddf3a4))
* **security:** add CSP meta tag, SRI hash for html2canvas, GoatCounter snippet ([63da44c](https://github.com/timdixon82/SWOT-Builder/commit/63da44c92eecaa0e3dcca4d52f15924feef36488))
* **security:** correct nosemgrep rule IDs in tweaks-panel.jsx ([c492935](https://github.com/timdixon82/SWOT-Builder/commit/c49293593bfb08b61d55504a9d7799247fa9c3a5))
* **security:** patch pre-tool-use.sh — six safety-hook vulnerabilities ([eb0be06](https://github.com/timdixon82/SWOT-Builder/commit/eb0be06b3c39e6a995c3316c53dc2c7bab266962))
* **security:** patch pre-tool-use.sh — six safety-hook vulnerabilities ([bd50599](https://github.com/timdixon82/SWOT-Builder/commit/bd50599cca1505becef5469ad73111da709bc4b3))
* **security:** pin WebLLM CDN URL to version 0.2.83 (ADR 0007 / Jed finding 3) ([01a1f57](https://github.com/timdixon82/SWOT-Builder/commit/01a1f57e38acff7e6b7efe6fa78229bbea97a7f3))
* **security:** suppress pre-existing semgrep findings with rationale ([f357ddc](https://github.com/timdixon82/SWOT-Builder/commit/f357ddc7b3291ecc9b50c709fca1ba2e66217a05))
