# Hi, I'm Simon

Computer Science graduate (University of Essex), based in Colchester, UK. I find and fix correctness bugs in widely used open-source projects, and I build small ML, automation and web tools.

## Open source

110+ pull requests merged across 30+ public repositories. Most are bugs I found myself by checking code against specs, edge-case inputs or real failure paths, then fixed with a test that fails before and passes after.

- **Jenkins ecosystem (38 merged PRs across 13 repos):**
  - [jenkinsci/jenkins](https://github.com/jenkinsci/jenkins/pulls?q=is%3Apr+author%3Asimonkundrik+is%3Amerged): build Parameters dialog, deleted-user links and avatars, artifact list labels, HTML escaping on Build Time Trend, accessible configure links and Corepack handling.
  - [jenkinsci/plugin-installation-manager-tool](https://github.com/jenkinsci/plugin-installation-manager-tool/pulls?q=is%3Apr+author%3Asimonkundrik+is%3Amerged): dependency resolution, manifest parsing, empty YAML and BOM handling, cache isolation and credential parsing edge cases.
  - Plugins and Helm charts: [timestamper-plugin](https://github.com/jenkinsci/timestamper-plugin/pulls?q=is%3Apr+author%3Asimonkundrik+is%3Amerged), [helm-charts](https://github.com/jenkinsci/helm-charts/pulls?q=is%3Apr+author%3Asimonkundrik+is%3Amerged), [pipeline-graph-view-plugin](https://github.com/jenkinsci/pipeline-graph-view-plugin/pulls?q=is%3Apr+author%3Asimonkundrik+is%3Amerged), [analysis-model](https://github.com/jenkinsci/analysis-model/pulls?q=is%3Apr+author%3Asimonkundrik+is%3Amerged), [gitlab-plugin](https://github.com/jenkinsci/gitlab-plugin/pulls?q=is%3Apr+author%3Asimonkundrik+is%3Amerged), plus fixes in `credentials-plugin`, `git-client-plugin`, `gitea-plugin`, `github-checks-plugin`, `junit-plugin` and `mcp-server-plugin`.
- [brianvoe/gofakeit](https://github.com/brianvoe/gofakeit/pulls?q=is%3Apr+author%3Asimonkundrik+is%3Amerged) and [go-faker/faker](https://github.com/go-faker/faker/pulls?q=is%3Apr+author%3Asimonkundrik+is%3Amerged): fake data that wasn't valid. ABA routing numbers, Luhn card digits, ISBN-10, ISIN and UPC check digits, SSN and EIN prefixes, Bitcoin addresses.
- [harrisiirak/cron-parser](https://github.com/harrisiirak/cron-parser/pulls?q=is%3Apr+author%3Asimonkundrik+is%3Amerged) and [Hexagon/croner](https://github.com/Hexagon/croner/pulls?q=is%3Apr+author%3Asimonkundrik+is%3Amerged): DST handling, strict validation of cron syntax.
- [quagmt/udecimal](https://github.com/quagmt/udecimal/pulls?q=is%3Apr+author%3Asimonkundrik+is%3Amerged): decimal parsing, binary unmarshalling and square-root edge cases.
- [omgovich/colord](https://github.com/omgovich/colord/pulls?q=is%3Apr+author%3Asimonkundrik+is%3Amerged), [tinycolor](https://github.com/scttcper/tinycolor/pull/275), [react-colorful](https://github.com/omgovich/react-colorful/pulls?q=is%3Apr+author%3Asimonkundrik+is%3Amerged): rounding of exact halves in colour conversions.
- [websockets/ws](https://github.com/websockets/ws/pulls?q=is%3Apr+author%3Asimonkundrik+is%3Amerged), [vuejs/core](https://github.com/vuejs/core/pull/16161), [faker-js/faker](https://github.com/faker-js/faker/pulls?q=is%3Apr+author%3Asimonkundrik+is%3Amerged), [validator.js](https://github.com/validatorjs/validator.js/pulls?q=is%3Apr+author%3Asimonkundrik+is%3Amerged), [pydantic-extra-types](https://github.com/pydantic/pydantic-extra-types/pulls?q=is%3Apr+author%3Asimonkundrik+is%3Amerged), [gajus/liqe](https://github.com/gajus/liqe/pulls?q=is%3Apr+author%3Asimonkundrik+is%3Amerged): smaller fixes in widely used JS/TS and Python libraries.

I use AI tools like Claude Code day to day. Nothing goes into a PR until it has a failing test that now passes and I can explain why.

## Projects

- [Kundrik Apps](https://kundrikapps.co.uk): lightweight monitoring and Atlassian tools. Includes 6 live proxy-free stateful delta-monitoring Actors on the [Apify Store](https://apify.com/simon_kundrik) (Shopify, multi-ATS job boards, SEC EDGAR, GitHub/package CVEs, RSS and status/SSL), ready-to-import n8n workflows in [apify-n8n-delta-monitors](https://github.com/simonkundrik/apify-n8n-delta-monitors), and zero-egress Forge apps for Jira and Confluence (currently in Atlassian Marketplace review).
- [plate-vision](https://github.com/simonkundrik/plate-vision): estimates meal calories from one photo, entirely on the device. PyTorch exported to ONNX, running on Android and in the browser, with calibrated uncertainty ranges instead of false precision.
- [kindred](https://github.com/simonkundrik/kindred): a pet-matching quiz that matches on temperament and what your life can sustain, not on looks. Runs in the browser, no account needed.
- [tuore-app](https://github.com/simonkundrik/tuore-app): a meal-planning PWA that builds recipes from groceries actually in stock at a local supermarket, with live prices.

## Find me

- [kundrikapps.co.uk](https://kundrikapps.co.uk)
- [LinkedIn](https://www.linkedin.com/in/simon-kundrik-aa2b40204)
- Colchester, UK. Open to hybrid and remote graduate roles where getting the details right matters.
