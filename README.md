# Hi, I'm Simon

I maintain three Jenkins plugins, [HTTP Request](https://github.com/jenkinsci/http-request-plugin), [Run Condition](https://github.com/jenkinsci/run-condition-plugin) and [Job DSL](https://github.com/jenkinsci/job-dsl-plugin). I also run [Kundrik Apps](https://kundrikapps.co.uk), where I build tools for Jira, Confluence and workflow automation.

I'm a Computer Science graduate from the University of Essex, based in Colchester, UK. I'm open to graduate software engineering roles in London, hybrid or remote, especially in developer tools, CI/CD and test automation.

## What I've shipped in Jenkins

I joined the maintainer teams for all three plugins in December 2026. I review pull requests, write regression tests and manage releases.

- **HTTP Request.** I managed [12 releases](https://github.com/jenkinsci/http-request-plugin/releases) between 16 and 20 December 2026. Pipelines can now [stream responses from agents](https://github.com/jenkinsci/http-request-plugin/pull/368) and read the status and headers before the download finishes. I also fixed [requests that stayed open after a build was cancelled](https://github.com/jenkinsci/http-request-plugin/pull/389) and made [HTTPS connection setup respect the configured timeout](https://github.com/jenkinsci/http-request-plugin/pull/391).
- **Run Condition.** A job set to run between `23:00` and `06:00` rejected `00:15`. I [fixed the overnight comparison](https://github.com/jenkinsci/run-condition-plugin/pull/192) and added regression tests for both ends of the window. The fix shipped in [release 301](https://github.com/jenkinsci/run-condition-plugin/releases/tag/301.va_93cdb_a_06016).
- **[Job DSL](https://github.com/jenkinsci/job-dsl-plugin).** I added a [dry run option](https://github.com/jenkinsci/job-dsl-plugin/pull/2695) to Freestyle and Pipeline builds. Teams can now preview which jobs a script would create, update or remove before applying the changes.
- **Core and tooling.** My [7 merged changes to Jenkins core](https://github.com/jenkinsci/jenkins/pulls?q=is%3Apr+author%3Asimonkundrik+is%3Amerged) include giving screen readers a name for each Configure link. My [13 changes to the plugin installation manager](https://github.com/jenkinsci/plugin-installation-manager-tool/pulls?q=is%3Apr+author%3Asimonkundrik+is%3Amerged) cover dependency resolution, manifest parsing and cache isolation.

## Open source

As of December 2026, I've had [203 pull requests merged across 36 public repositories outside my own account](https://github.com/search?type=pullrequests&q=is%3Apr+is%3Amerged+is%3Apublic+author%3Asimonkundrik+-user%3Asimonkundrik). Of those, [128 were in the Jenkins project](https://github.com/search?type=pullrequests&q=is%3Apr+is%3Amerged+author%3Asimonkundrik+org%3Ajenkinsci+org%3Ajenkins-infra) (125 in `jenkinsci` and 3 in `jenkins-infra`).

I like finding bugs that quietly give the wrong answer. I usually start with a small failing example, then check it against a spec, another implementation or a real browser.

| Project | What I fixed |
| --- | --- |
| [udecimal](https://github.com/quagmt/udecimal/pull/52) Â· Go | Decoding `1.23` into a reused variable could leave digits from the previous value. |
| [cron-parser](https://github.com/harrisiirak/cron-parser/pull/471) Â· TypeScript | A daylight saving change that removed the midnight hour could skip a whole day. |
| [react-colorful](https://github.com/omgovich/react-colorful/pull/245) Â· TypeScript | A malformed colour with 50,000 digits took 18 seconds to reject. My fix brought it down to about 1 ms in the same test. |
| [gofakeit](https://github.com/brianvoe/gofakeit/pull/413) Â· Go | Generated routing numbers could fail their own checksum. I also fixed [nine-character ISBN-10s](https://github.com/brianvoe/gofakeit/pull/412). |

I've also contributed to [Vue](https://github.com/vuejs/core/pull/16161), [ws](https://github.com/websockets/ws/pulls?q=is%3Apr+author%3Asimonkundrik+is%3Amerged), [Pydantic Extra Types](https://github.com/pydantic/pydantic-extra-types/pulls?q=is%3Apr+author%3Asimonkundrik+is%3Amerged) and [validator.js](https://github.com/validatorjs/validator.js/pulls?q=is%3Apr+author%3Asimonkundrik+is%3Amerged). I use coding assistants in my day-to-day work and verify the changes I submit.

## Projects

- **[Kundrik Apps](https://kundrikapps.co.uk)**. I built and submitted four Atlassian Forge apps for Marketplace review. They cover Confluence search and bulk edits, Jira sprint cards, timesheets and release notes. I also published [six Apify monitors](https://apify.com/simon_kundrik) with [n8n workflows](https://github.com/simonkundrik/apify-n8n-delta-monitors) that alert teams when prices, vacancies, filings, software releases, feeds or service status change.
- **[plate-vision](https://github.com/simonkundrik/plate-vision)**. An on-device model that estimates a calorie range from one meal photo. I trained it in PyTorch and exported it to ONNX for Android and the browser.
- **[Tuore](https://github.com/simonkundrik/tuore-app)**. A meal planner that builds recipes around local supermarket stock and prices.
- **[Kindred](https://github.com/simonkundrik/kindred)**. A browser-based quiz that matches pets to your routine and their temperament.

[LinkedIn](https://www.linkedin.com/in/simon-kundrik-aa2b40204/) Â· [Kundrik Apps](https://kundrikapps.co.uk)
