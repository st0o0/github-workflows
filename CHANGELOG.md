# Changelog

## [1.2.3](https://github.com/st0o0/github-workflows/compare/v1.2.2...v1.2.3) (2026-12-30)


### Maintenance

* **deps:** update danielpalme/ReportGenerator-GitHub-Action digest to 88efc4c ([ecba907](https://github.com/st0o0/github-workflows/commit/ecba907d7e1c8a4a3dd5f94e148cf6c0cc6ba1f0))
* **deps:** update danielpalme/ReportGenerator-GitHub-Action digest to 9535cb1 ([c81f17f](https://github.com/st0o0/github-workflows/commit/c81f17fba64cb1c4cedefa25aba09d19f5dc8625))

## [1.2.2](https://github.com/st0o0/github-workflows/compare/v1.2.1...v1.2.2) (2026-12-21)


### Bug Fixes

* **labeler:** preserve autorelease labels from release-please ([cb1d730](https://github.com/st0o0/github-workflows/commit/cb1d730c7a6d892cc76c84bd429a9162fb110511))


### Maintenance

* **deps:** update actions/upload-pages-artifact digest to 184611a ([2376d53](https://github.com/st0o0/github-workflows/commit/2376d535d36af9f8b631beaf9412a61501719fae))
* **deps:** update github/codeql-action digest to 536ab0c ([78702ea](https://github.com/st0o0/github-workflows/commit/78702eaa77f464d37f218ce619525195223a4eea))
* **deps:** update golangci/golangci-lint-action action to v10 ([0ed8976](https://github.com/st0o0/github-workflows/commit/0ed8976279305c2b5d315e8dc7d39872d14207de))
* **deps:** update googleapis/release-please-action digest to 27f1e90 ([9137bfd](https://github.com/st0o0/github-workflows/commit/9137bfdde14d22670544f4a1552c0c28c7070109))
* **deps:** update googleapis/release-please-action digest to 551209b ([c9aa3d0](https://github.com/st0o0/github-workflows/commit/c9aa3d03ceeea3af7b719d546278bc474faf3720))
* **deps:** update reviewdog/action-actionlint digest to baca625 ([0c6a7eb](https://github.com/st0o0/github-workflows/commit/0c6a7ebf819eccfe14513b637414d1d189fa1de9))
* **deps:** update reviewdog/action-actionlint digest to d45c560 ([026da94](https://github.com/st0o0/github-workflows/commit/026da94c3b02e2a40e0068a33766ac65d2172c28))

## [1.2.1](https://github.com/st0o0/github-workflows/compare/v1.2.0...v1.2.1) (2026-12-12)


### Bug Fixes

* **security:** build scan and release images without layer cache ([b6bf53c](https://github.com/st0o0/github-workflows/commit/b6bf53cc1ebf2b172a706b518e0d3285f8430d81))


### Maintenance

* **deps:** update reviewdog/action-actionlint digest to 63472f1 ([7490bb3](https://github.com/st0o0/github-workflows/commit/7490bb3e14b4fc45f7c88d33bb2c677d0864ef91))

## [1.2.0](https://github.com/st0o0/github-workflows/compare/v1.1.0...v1.2.0) (2026-12-11)


### Features

* **dotnet-ci:** run the full dotnet format check instead of whitespace only ([8cf1fff](https://github.com/st0o0/github-workflows/commit/8cf1fff6b2ae085c2508b568ba9629be9af499c0))


### Bug Fixes

* **dotnet-ci:** fail the slopwatch step on warnings ([8d8b59c](https://github.com/st0o0/github-workflows/commit/8d8b59c657c434d8fa4f6c37eac36efd748e2d2c))
* **go-ci:** use pipe-separated GOPROXY to survive transient proxy errors ([140d0ea](https://github.com/st0o0/github-workflows/commit/140d0ea954c12d5496d6b2073f11075c887d71f1))


### Maintenance

* **deps:** update actions/setup-node digest to 8fccf15 ([18c2dd1](https://github.com/st0o0/github-workflows/commit/18c2dd194228e29081e5f75b5451a009b2fef744))
* **deps:** update astral-sh/setup-uv action to v10.4.1 ([656ee42](https://github.com/st0o0/github-workflows/commit/656ee4265cda27f2336f1bad305d5482d05b7d1c))
* **deps:** update astral-sh/setup-uv action to v10.4.2 ([2c4419e](https://github.com/st0o0/github-workflows/commit/2c4419e40231a32a17953fc4ff29e2373e9965a7))
* **deps:** update danielpalme/ReportGenerator-GitHub-Action digest to bda4c92 ([0f81b80](https://github.com/st0o0/github-workflows/commit/0f81b80d476765cf6515e4f7d00ac404ac3d9ba8))
* **deps:** update danielpalme/ReportGenerator-GitHub-Action digest to fd404d0 ([2c462db](https://github.com/st0o0/github-workflows/commit/2c462db10e134735f5c585eea029d7f4e81090aa))
* **deps:** update github/codeql-action digest to 8195958 ([3ae306a](https://github.com/st0o0/github-workflows/commit/3ae306a33777dca9322e7e581162426d0d647dc4))
* **deps:** update googleapis/release-please-action digest to 21a2b05 ([22c5a2b](https://github.com/st0o0/github-workflows/commit/22c5a2b783e780ea00ac9e1393f6985ba1d4cf6a))
* **deps:** update googleapis/release-please-action digest to 668c1de ([bd0cd04](https://github.com/st0o0/github-workflows/commit/bd0cd04bf96cc408e3cd4d49efebd0799a45154d))
* **deps:** update reviewdog/action-actionlint digest to 21b0d2b ([c72f81d](https://github.com/st0o0/github-workflows/commit/c72f81dcca1dd45a84f7ad8577e7f96ec8cd4180))

## [1.1.0](https://github.com/st0o0/github-workflows/compare/v1.0.0...v1.1.0) (2026-11-28)


### Features

* **go-ci:** add ci-setup and ci-post-build hooks and a configurable unit timeout ([3f3d98d](https://github.com/st0o0/github-workflows/commit/3f3d98dec56a3f4d763dcc00afe88a184c657027))


### Bug Fixes

* **ci:** drop duplicated v prefix in major tag message ([82d736f](https://github.com/st0o0/github-workflows/commit/82d736f9708e428fc82ae82556b5063710d68a0f))


### Maintenance

* commit Renovate updates as fix(deps) so they trigger a release ([a733465](https://github.com/st0o0/github-workflows/commit/a733465c3b1b7fde763d3d36e4ac6f289e5a371d))
* **deps:** Pin dependencies ([5e0e791](https://github.com/st0o0/github-workflows/commit/5e0e791e682123e6730339e370d875536461aa40))
* release on chore commits instead of committing dependency updates as fix ([d48214c](https://github.com/st0o0/github-workflows/commit/d48214c43cb0f0f9053a64999875eefab91c0e62))

## 1.0.0 (2026-11-28)


### Features

* add CI validation, release-please versioning, and renovate config ([0b5cd97](https://github.com/st0o0/github-workflows/commit/0b5cd9793f0c21a5de9c7303d81e10c4bbfbc943))
* add coverage report and optional locked-mode to dotnet-ci ([cb69b73](https://github.com/st0o0/github-workflows/commit/cb69b7355609f4cfce48ffcd28f236f944e681e7))
* add custom Renovate manager for golangci-lint version tracking ([5d3b91a](https://github.com/st0o0/github-workflows/commit/5d3b91adb084dc7f7b366c6524926e13942dc2ad))
* add dev-build label and improve leetspeak color mappings ([92b2307](https://github.com/st0o0/github-workflows/commit/92b2307210f0e6fb01c185b1abc69c8a8b3fc0d9))
* add dotnet docker release, nuget release, and dotnet dev-build workflows ([73cf4c4](https://github.com/st0o0/github-workflows/commit/73cf4c44fd6192ed1aac8043376cd76cd3abadd8))
* add fetch-depth input to docs workflow ([a499f16](https://github.com/st0o0/github-workflows/commit/a499f168bf694e16d6be524efefc0aa9cef6e2cd))
* add filesystem scan mode to security workflow ([d6e0d7f](https://github.com/st0o0/github-workflows/commit/d6e0d7f59374833e5c3a657a9e692b603349dfaf))
* add granular labeler categories and document labeler/labels permissions fix ([c009151](https://github.com/st0o0/github-workflows/commit/c009151180b84178d19ef81076691411dd7584b5))
* add msbuild-properties input to dotnet-build-nuget ([659883c](https://github.com/st0o0/github-workflows/commit/659883cb854e13bd6ae8efc7fb1e62d1ce04f45c))
* add python-ci reusable workflow (uv sync, pytest, ruff) ([704db17](https://github.com/st0o0/github-workflows/commit/704db1764378875236c4dadb5eb38d702243078d))
* add release-please manifest config ([70ef92f](https://github.com/st0o0/github-workflows/commit/70ef92f4d21c5527539da366690c473e6d321a94))
* add reusable workflows for Go, .NET, Docker, and docs ([38a6395](https://github.com/st0o0/github-workflows/commit/38a6395dfe94bc20028a4c4e71bb1aeb11fc65b4))
* Allow Trivy config file for scan tuning ([37eb5d1](https://github.com/st0o0/github-workflows/commit/37eb5d1b8dfcc3f7970d37531566776d4eb14911))
* attach nupkg to GitHub release, update readme examples ([4124bd0](https://github.com/st0o0/github-workflows/commit/4124bd0f79d92c882eab0205a65a769f8637af2a))
* check go.mod and go.sum are tidy in Go CI ([794fe47](https://github.com/st0o0/github-workflows/commit/794fe47ebe82c1da871b9444bfea7c0efd1852a3))
* **ci:** add dotnet and test platform telemetry opt-out env vars ([c28cad0](https://github.com/st0o0/github-workflows/commit/c28cad0b335d729bde777222a912eda30d6cdc2e))
* **ci:** add slopwatch analysis to dotnet-ci lint job ([55e265a](https://github.com/st0o0/github-workflows/commit/55e265aeb7c517cece2da4a09db2e537b76c6248))
* cosign signing for dev builds, SHA-pin installer, add verify step ([31fe04b](https://github.com/st0o0/github-workflows/commit/31fe04bcd29d5b59ea194f0fc28fffbe0994b236))
* decouple release-please from build workflows ([0204520](https://github.com/st0o0/github-workflows/commit/0204520bbd870c02b91e0365eead5ca0779cb9b3))
* **dotnet-build-nuget:** add ci-setup and ci-post-build hooks ([a38bddd](https://github.com/st0o0/github-workflows/commit/a38bddd3eb5071b40f95bb45568445d16700eca7))
* **dotnet-ci:** add ci-setup and ci-post-build plugin-point hooks ([88234a5](https://github.com/st0o0/github-workflows/commit/88234a5dcae1ada5703ddf13ce630b2737b1f4ae))
* enable dependency caching in docs and CodeQL workflows ([7a825dc](https://github.com/st0o0/github-workflows/commit/7a825dc7fc38fc767c0bf8dbdb8e30a9893e3f0e))
* make version optional in dotnet-build-nuget ([2cf58bc](https://github.com/st0o0/github-workflows/commit/2cf58bc93b4b2138163cf5ad349b5d1fd93ca467))
* migrate docker workflows to multi-stage builds ([334a742](https://github.com/st0o0/github-workflows/commit/334a7429c66969e65571f4df248a86d406354b7a))
* modular build and docker workflows with pnpm support ([7f9f45d](https://github.com/st0o0/github-workflows/commit/7f9f45d36f840709e1db0e593c2883192af681ff))
* remove e2e job and input from go-ci workflow ([7985d03](https://github.com/st0o0/github-workflows/commit/7985d030c244ac9ac7c0df51b6960233446a7993))
* replace security.yml with unified docksec.yml workflow ([137206c](https://github.com/st0o0/github-workflows/commit/137206cbe90bf672dc3443e4fc39d97c94a5872e))
* **security:** add registry-image scan type for post-release GHCR scanning ([e11faf7](https://github.com/st0o0/github-workflows/commit/e11faf78e4f7a2a380598b0c33cc7f107da99b2d))


### Bug Fixes

* add category to CodeQL analyze step ([4c09a72](https://github.com/st0o0/github-workflows/commit/4c09a72847dc2b9c2560ca37df6787ccd5be67bb))
* add explicit SARIF upload categories to prevent code scanning config mismatch ([43eb0d7](https://github.com/st0o0/github-workflows/commit/43eb0d751d4cf376678183dd4464fb09060dd8d6))
* add missing dotnet restore step before publish ([5954f08](https://github.com/st0o0/github-workflows/commit/5954f089cf9bc1955605984751f659304f7ee405))
* **ci:** add Go telemetry opt-out, scope dotnet env vars in docs workflow ([34d84f3](https://github.com/st0o0/github-workflows/commit/34d84f34518e81bc6fdc7298b2ef12e75b268d0d))
* **ci:** use dotnet slopwatch instead of bare slopwatch command ([22fdf37](https://github.com/st0o0/github-workflows/commit/22fdf373396b9481f792bffa831899f37b5d36ec))
* consistent versioning across workflows and OCI metadata ([c971401](https://github.com/st0o0/github-workflows/commit/c97140150102952ced7027f8b2edad4b42898d68))
* copy SARIF to writable dir before sanitizing N/A severity values ([0aa1140](https://github.com/st0o0/github-workflows/commit/0aa114017fdb00850eaf9787fca435b0508c0164))
* create placeholder Dockerfile for compose-only DockSec scans ([5fd87df](https://github.com/st0o0/github-workflows/commit/5fd87df8579690605a940c04cd35e0e41bc630ff))
* dotnet format takes solution as positional arg, not --solution ([4688245](https://github.com/st0o0/github-workflows/commit/4688245e149f93f3c195d8f308ab41bfd6c14653))
* enable sync-labels to remove mismatched labels ([e2e3eeb](https://github.com/st0o0/github-workflows/commit/e2e3eebaadff9240dfe57a2e5b18e269b686f10e))
* explicitly set dockerfile to placeholder for compose-only DockSec scans ([050e743](https://github.com/st0o0/github-workflows/commit/050e74319755ee30c1d5350aa9732c7a32aba805))
* pass runtime identifier to dotnet restore ([6a97173](https://github.com/st0o0/github-workflows/commit/6a97173f70b5309e91aee49ec6000499e2b14032))
* pin hadolint-action to v3.1.0 (v3 tag does not exist) ([51bf746](https://github.com/st0o0/github-workflows/commit/51bf746bde7a390705173f3094579ca0a76441f4))
* prevent setup-dotnet cache failure without lock files, fix coverage glob ([1ca4779](https://github.com/st0o0/github-workflows/commit/1ca4779cc4fd1e2c825ba68b9ecc2819da3281f6))
* remove top-level permissions restriction from example template ([117a6ef](https://github.com/st0o0/github-workflows/commit/117a6efb9cbba5660a67c217b3961e971675e0bc))
* remove unnecessary pull-requests permission from nuget build job ([dcafd4e](https://github.com/st0o0/github-workflows/commit/dcafd4ee128ae61a46b4bf7899d02804f0b20143))
* restore Release configuration for NuGet build, test and pack ([8766499](https://github.com/st0o0/github-workflows/commit/87664991063ebedfdff18b5ecf3b0ebcf3c09428))
* review findings -- names, cache keys, injection, coverage, action versions ([f428a3e](https://github.com/st0o0/github-workflows/commit/f428a3e75f7ebb9f6fa63941e4f63f2529803260))
* sanitize N/A severity values in SARIF before upload ([5cca7f0](https://github.com/st0o0/github-workflows/commit/5cca7f033709e9c24f5f07e5e7d7c0da3c2480e4))
* **security:** align permissions across all jobs for caller compatibility ([3d3b898](https://github.com/st0o0/github-workflows/commit/3d3b898253ed1444c50d6470ff6540edf6a734f4))
* **security:** check registry image exists before scanning ([c87a439](https://github.com/st0o0/github-workflows/commit/c87a439b140f73cec4604066c281f5487ebaf1cb))
* separate restore/build/test steps, avoid redundant restores ([9f07035](https://github.com/st0o0/github-workflows/commit/9f07035f0bb542b56375e82613cdf1bf2a55351e))
* skip docs in trivy scan, harden security/dotnet-ci, drop dead workflows ([a45eeb7](https://github.com/st0o0/github-workflows/commit/a45eeb76f2050b117836b5a8fb225893d115dd89))
* skip SARIF upload when trivy.sarif does not exist ([7bbd8cd](https://github.com/st0o0/github-workflows/commit/7bbd8cd8e5334a278de893e4d79cc007e06a41f8))
* upgrade pnpm-ci to Node 24 and resolve pnpm version detection ([75b62fe](https://github.com/st0o0/github-workflows/commit/75b62fe7be1bb65903a6618e0d24b7fb587a211c))
* use --solution flag for dotnet test (MTP requires it) ([4dde2a2](https://github.com/st0o0/github-workflows/commit/4dde2a2e9b7dec4afc3fc30f260ad697d392b4b8))
* use --solution flag for dotnet test and dotnet format ([7a90dd6](https://github.com/st0o0/github-workflows/commit/7a90dd6377d73cd652e8a8aa42f12d2531341198))
* use positional args for dotnet restore/build/test (no --solution flag) ([924ff3a](https://github.com/st0o0/github-workflows/commit/924ff3add42943fd90faf74dcf7499d7b958681e))
* use secret instead of input for NUGET_USER ([d392ce8](https://github.com/st0o0/github-workflows/commit/d392ce87bbdc1fbe56bb3b3ecd934d3f0f95282e))
* use softprops/action-gh-release for nupkg upload ([fa0ccc3](https://github.com/st0o0/github-workflows/commit/fa0ccc35ecbaf4bdf5523db4362558c230db67b9))
* use v5 tag for ReportGenerator action to avoid short SHA rejection ([07de7a4](https://github.com/st0o0/github-workflows/commit/07de7a4aaf0f2ce16ecf41d737bad2352bfdb918))
* wrap long dotnet build command to pass yaml-lint ([69fe4d0](https://github.com/st0o0/github-workflows/commit/69fe4d0ecf5df3c8cf5b98515a964e976769daf3))


### Refactors

* align dotnet steps between CI and NuGet build workflows ([0df19b8](https://github.com/st0o0/github-workflows/commit/0df19b898bc919adaf6905c5a020c8f7d3d8e5d2))
* merge security-docker and security-dotnet into single security workflow ([d9688cc](https://github.com/st0o0/github-workflows/commit/d9688cc308ef5f889bb8312e9da42c155a96d5ff))
* migrate docs workflow to pnpm ([2d65254](https://github.com/st0o0/github-workflows/commit/2d65254ec3c24276036c2c556893bae7f7a20380))
* remove golangci-lint version input, use go.mod tool directive ([64b838e](https://github.com/st0o0/github-workflows/commit/64b838e10059d439a6a1d446bbe2de78d8ff886b))
* remove nuget-audit from security workflow ([245dd2e](https://github.com/st0o0/github-workflows/commit/245dd2e8391a36d5f600a0e18f3872c581d006d2))
* rename jobs for cleaner GitHub check names ([c9c1ff6](https://github.com/st0o0/github-workflows/commit/c9c1ff620983db3676e939ea693231def4934191))
* rename pnpm-ci to frontend-ci ([39d5778](https://github.com/st0o0/github-workflows/commit/39d577851236c34934ba5bb9556dbba9f911c50d))
* rename workflows to consistent naming convention ([872ad5e](https://github.com/st0o0/github-workflows/commit/872ad5ed20b71fcc1ed39371aa0de519b7692df9))
* **security:** remove registry-image scan type, keep local image and fs only ([f59ce25](https://github.com/st0o0/github-workflows/commit/f59ce251705bb1673d71785c1f2daf3c8de5a8ba))
* **security:** replace trivy-config input with skip-dirs ([0535d4b](https://github.com/st0o0/github-workflows/commit/0535d4bf73b342164bae4bad3eb6bfd8df4b9046))
* Separate NuGet build and publish workflows ([7e0b2a3](https://github.com/st0o0/github-workflows/commit/7e0b2a30511c315e4dfba8129d3eb973179e61c6))
* switch dotnet-release-nuget from GitVersion to release-please ([e02fcd4](https://github.com/st0o0/github-workflows/commit/e02fcd4bf74968cb1dbb5fcab3c23ea1120ea313))
* switch nuget publish from API key to Trusted Publishing (OIDC) ([cef31be](https://github.com/st0o0/github-workflows/commit/cef31be8d2975eecb1cb8c7b130a86efc540b79d))
