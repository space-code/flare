# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

#### 3.x Releases
- `3.3.x` Releases - [3.3.2](#332) | [3.3.1](#331) | [3.3.0](#330)
- `3.2.x` Releases - [3.2.0](#320)
- `3.1.x` Releases - [3.1.0](#310)
- `3.0.x` Releases - [3.0.2](#302) | [3.0.1](#301) | [3.0.0](#300)

#### 2.x Releases
- `2.0.x` Releases - [2.0.0](#200)

#### 1.x Releases
- `1.0.x` Releases - [1.0.0](#100)

---
<!-- git-cliff: end of header -->
## [Unreleased]

### Miscellaneous Tasks
- Update runners
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#280](https://github.com/space-code/flare/pull/280).

## [3.3.2](https://github.com/space-code/flare/releases/tag/3.3.2)

Released on 2026-11-06. All issues associated with this milestone can be found using this [filter](https://github.com/space-code/flare/milestones?state=closed&q=3.3.2).

### Bug Fixes
- Ci
  - Fixed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#261](https://github.com/space-code/flare/pull/261).

### Chore
- Update dependency pointfreeco/swift-snapshot-testing to v1.19.7
  - Contributed by [@renovate[bot]](https://github.com/renovate[bot]) in Pull Request [#252](https://github.com/space-code/flare/pull/252).
- Update dependency pointfreeco/swift-snapshot-testing to v1.19.6
  - Contributed by [@renovate[bot]](https://github.com/renovate[bot]) in Pull Request [#245](https://github.com/space-code/flare/pull/245).
- Update dependency pointfreeco/swift-snapshot-testing to v1.19.5
  - Contributed by [@renovate[bot]](https://github.com/renovate[bot]) in Pull Request [#242](https://github.com/space-code/flare/pull/242).

## [3.3.1](https://github.com/space-code/flare/releases/tag/3.3.1)

Released on 2026-08-30. All issues associated with this milestone can be found using this [filter](https://github.com/space-code/flare/milestones?state=closed&q=3.3.1).

### Documentation
- Update `README.md`
  - Documented by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#188](https://github.com/space-code/flare/pull/188).

### Miscellaneous Tasks
- Update `ci.yml`
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#207](https://github.com/space-code/flare/pull/207).

### Testing
- Fix tests
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#235](https://github.com/space-code/flare/pull/235).

### Chore
- Update dependency pointfreeco/swift-snapshot-testing to v1.19.4
  - Contributed by [@renovate[bot]](https://github.com/renovate[bot]) in Pull Request [#197](https://github.com/space-code/flare/pull/197).
- Update dependency apple/swift-docc-plugin to v1.5.0
  - Contributed by [@renovate[bot]](https://github.com/renovate[bot]) in Pull Request [#204](https://github.com/space-code/flare/pull/204).

## [3.3.0](https://github.com/space-code/flare/releases/tag/3.3.0)

Released on 2026-02-19. All issues associated with this milestone can be found using this [filter](https://github.com/space-code/flare/milestones?state=closed&q=3.3.0).

### Documentation
- Update `README.md`
  - Documented by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#151](https://github.com/space-code/flare/pull/151).

### Features
- Add the `originalID` property to `StoreTransaction`
  - Implemented by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#186](https://github.com/space-code/flare/pull/186).
- Add release workflow for GitHub Actions
  - Implemented by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#148](https://github.com/space-code/flare/pull/148).
- Add conventional-pr.yml for PR validation
  - Implemented by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#130](https://github.com/space-code/flare/pull/130).
- Switch from mint to mise
  - Implemented by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#140](https://github.com/space-code/flare/pull/140).

### Miscellaneous Tasks
- Bumpd dependencies
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#185](https://github.com/space-code/flare/pull/185).
- Add a test plan for the macOS action
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#167](https://github.com/space-code/flare/pull/167).
- Add codeowners
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#165](https://github.com/space-code/flare/pull/165).
- Remove `.swiftpm`
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#163](https://github.com/space-code/flare/pull/163).
- Remove dependabot
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#162](https://github.com/space-code/flare/pull/162).
- Bump the danger version
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#164](https://github.com/space-code/flare/pull/164).
- Add `.spi.yml`
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#150](https://github.com/space-code/flare/pull/150).
- Update the codecov action
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#149](https://github.com/space-code/flare/pull/149).
- Add GitHub issue and PR templates
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#146](https://github.com/space-code/flare/pull/146).
- Automate code formatting and linting with git hooks
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#145](https://github.com/space-code/flare/pull/145).
- Update building and testing configurations
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#137](https://github.com/space-code/flare/pull/137).
- Update ruby version to `3.4.7`
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#141](https://github.com/space-code/flare/pull/141).
- Add a configuration for the renovate bot
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#135](https://github.com/space-code/flare/pull/135).

### Testing
- Update mocks for unit testing
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#187](https://github.com/space-code/flare/pull/187).

### Uncategorized Changes
- Add renovate.json
  - Contributed by [@renovate[bot]](https://github.com/renovate[bot]) in Pull Request [#131](https://github.com/space-code/flare/pull/131).

### Chore
- Update dependency pointfreeco/swift-snapshot-testing to v1.18.9
  - Contributed by [@renovate[bot]](https://github.com/renovate[bot]) in Pull Request [#180](https://github.com/space-code/flare/pull/180).
- Update dependency apple/swift-docc-plugin to v1.4.6
  - Contributed by [@renovate[bot]](https://github.com/renovate[bot]) in Pull Request [#183](https://github.com/space-code/flare/pull/183).
- Update dependency space-code/concurrency to v0.3.1
  - Contributed by [@renovate[bot]](https://github.com/renovate[bot]) in Pull Request [#158](https://github.com/space-code/flare/pull/158).
- Update dependency space-code/atomic to v1.1.1
  - Contributed by [@renovate[bot]](https://github.com/renovate[bot]) in Pull Request [#159](https://github.com/space-code/flare/pull/159).

### New Contributors
* @renovate[bot] made their first contribution in [#180](https://github.com/space-code/flare/pull/180)

## [3.2.0](https://github.com/space-code/flare/releases/tag/3.2.0)

Released on 2025-11-03. All issues associated with this milestone can be found using this [filter](https://github.com/space-code/flare/milestones?state=closed&q=3.2.0).

### Uncategorized Changes
- Release `3.2.0`
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#127](https://github.com/space-code/flare/pull/127).
- Update `CHANGELOG.md`
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#126](https://github.com/space-code/flare/pull/126).
- Bump actions/upload-artifact from 4 to 5
  - Contributed by [@dependabot[bot]](https://github.com/dependabot[bot]) in Pull Request [#124](https://github.com/space-code/flare/pull/124).
- Bump actions/download-artifact from 4 to 6
  - Contributed by [@dependabot[bot]](https://github.com/dependabot[bot]) in Pull Request [#125](https://github.com/space-code/flare/pull/125).
- Bump github.com/pointfreeco/swift-snapshot-testing from 1.18.4 to 1.18.7
  - Contributed by [@dependabot[bot]](https://github.com/dependabot[bot]) in Pull Request [#122](https://github.com/space-code/flare/pull/122).
- Bump github.com/apple/swift-docc-plugin from 1.4.3 to 1.4.5
  - Contributed by [@dependabot[bot]](https://github.com/dependabot[bot]) in Pull Request [#116](https://github.com/space-code/flare/pull/116).
- Bump rexml from 3.3.9 to 3.4.2
  - Contributed by [@dependabot[bot]](https://github.com/dependabot[bot]) in Pull Request [#121](https://github.com/space-code/flare/pull/121).
- Add support for Swift 6.2
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#123](https://github.com/space-code/flare/pull/123).
- Bump actions/checkout from 4 to 5
  - Contributed by [@dependabot[bot]](https://github.com/dependabot[bot]) in Pull Request [#120](https://github.com/space-code/flare/pull/120).
- Bump github.com/pointfreeco/swift-snapshot-testing from 1.18.3 to 1.18.4
  - Contributed by [@dependabot[bot]](https://github.com/dependabot[bot]) in Pull Request [#114](https://github.com/space-code/flare/pull/114).

## [3.1.0](https://github.com/space-code/flare/releases/tag/3.1.0)

Released on 2025-04-06. All issues associated with this milestone can be found using this [filter](https://github.com/space-code/flare/milestones?state=closed&q=3.1.0).

### Features
- Enhance IRenewalInfo with renewalPrice and currenc…
  - Implemented by [@M7md-Ebrahim](https://github.com/M7md-Ebrahim) in Pull Request [#85](https://github.com/space-code/flare/pull/85).
- Enhance IStoreTransaction with price and currency …
  - Implemented by [@M7md-Ebrahim](https://github.com/M7md-Ebrahim) in Pull Request [#84](https://github.com/space-code/flare/pull/84).

### Uncategorized Changes
- Release `3.1.0`
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#108](https://github.com/space-code/flare/pull/108).
- Update `CHANGELOG.md`
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#113](https://github.com/space-code/flare/pull/113).
- Implement the isEligibleForIntroOffer property
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#112](https://github.com/space-code/flare/pull/112).
- Mark all snapshot tests with `@MainActor`
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#111](https://github.com/space-code/flare/pull/111).
- Bump github.com/pointfreeco/swift-snapshot-testing from 1.18.1 to 1.18.3
  - Contributed by [@dependabot[bot]](https://github.com/dependabot[bot]) in Pull Request [#110](https://github.com/space-code/flare/pull/110).
- Bump github.com/pointfreeco/swift-snapshot-testing from 1.15.3 to 1.18.1
  - Contributed by [@dependabot[bot]](https://github.com/dependabot[bot]) in Pull Request [#106](https://github.com/space-code/flare/pull/106).
- Update GitHub Actions Scripts
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#107](https://github.com/space-code/flare/pull/107).
- Bump github.com/space-code/concurrency from 0.1.0 to 0.2.0
  - Contributed by [@dependabot[bot]](https://github.com/dependabot[bot]) in Pull Request [#105](https://github.com/space-code/flare/pull/105).
- Bump github.com/apple/swift-docc-plugin from 1.3.0 to 1.4.3
  - Contributed by [@dependabot[bot]](https://github.com/dependabot[bot]) in Pull Request [#101](https://github.com/space-code/flare/pull/101).
- Update `publish-pages.yml`
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#100](https://github.com/space-code/flare/pull/100).
- Update `publish-pages.yml`
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#99](https://github.com/space-code/flare/pull/99).
- Release `3.1.0-rc.1`
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#97](https://github.com/space-code/flare/pull/97).
- Fix uploading test coverage
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#98](https://github.com/space-code/flare/pull/98).
- Update `CHANGELOG.md`
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#96](https://github.com/space-code/flare/pull/96).
- Update `upload_test_coverage_report`
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#95](https://github.com/space-code/flare/pull/95).
- Update `CHANGELOG.md`
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#94](https://github.com/space-code/flare/pull/94).
- Update the `FlareUI` package to Swift 6.0
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#93](https://github.com/space-code/flare/pull/93).
- Add full Swift concurrency support with Sendable requirements
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#92](https://github.com/space-code/flare/pull/92).
- Bump rexml from 3.3.6 to 3.3.9
  - Contributed by [@dependabot[bot]](https://github.com/dependabot[bot]) in Pull Request [#90](https://github.com/space-code/flare/pull/90).
- Bump github.com/pointfreeco/swift-snapshot-testing from 1.17.5 to 1.17.6
  - Contributed by [@dependabot[bot]](https://github.com/dependabot[bot]) in Pull Request [#89](https://github.com/space-code/flare/pull/89).
- Implement locale for StoreProduct
  - Contributed by [@zy19890102](https://github.com/zy19890102) in Pull Request [#82](https://github.com/space-code/flare/pull/82).
- Update `CONTRIBUTING.md`
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#74](https://github.com/space-code/flare/pull/74).
- Bump github.com/pointfreeco/swift-snapshot-testing from 1.17.4 to 1.17.5
  - Contributed by [@dependabot[bot]](https://github.com/dependabot[bot]) in Pull Request [#72](https://github.com/space-code/flare/pull/72).
- Bump github.com/apple/swift-docc-plugin from 1.4.2 to 1.4.3
  - Contributed by [@dependabot[bot]](https://github.com/dependabot[bot]) in Pull Request [#71](https://github.com/space-code/flare/pull/71).
- Update `README.md`
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#70](https://github.com/space-code/flare/pull/70).

### New Contributors
* @M7md-Ebrahim made their first contribution in [#85](https://github.com/space-code/flare/pull/85)

## [3.0.2](https://github.com/space-code/flare/releases/tag/3.0.2)

Released on 2024-09-04. All issues associated with this milestone can be found using this [filter](https://github.com/space-code/flare/milestones?state=closed&q=3.0.2).

### Features
- Product currencySymbol and ProductDiscount localizedPriceString
  - Implemented by [@zy19890102](https://github.com/zy19890102) in Pull Request [#66](https://github.com/space-code/flare/pull/66).

### Uncategorized Changes
- Release `3.0.2`
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#69](https://github.com/space-code/flare/pull/69).
- Update `CHANGELOG.md`
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#68](https://github.com/space-code/flare/pull/68).
- Update the code formatting
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#67](https://github.com/space-code/flare/pull/67).
- Bump github.com/apple/swift-docc-plugin from 1.4.1 to 1.4.2
  - Contributed by [@dependabot[bot]](https://github.com/dependabot[bot]) in Pull Request [#65](https://github.com/space-code/flare/pull/65).
- Bump rexml from 3.3.3 to 3.3.6
  - Contributed by [@dependabot[bot]](https://github.com/dependabot[bot]) in Pull Request [#63](https://github.com/space-code/flare/pull/63).
- Bump github.com/apple/swift-docc-plugin from 1.3.0 to 1.4.1
  - Contributed by [@dependabot[bot]](https://github.com/dependabot[bot]) in Pull Request [#64](https://github.com/space-code/flare/pull/64).

### New Contributors
* @zy19890102 made their first contribution in [#66](https://github.com/space-code/flare/pull/66)

## [3.0.1](https://github.com/space-code/flare/releases/tag/3.0.1)

Released on 2024-08-09. All issues associated with this milestone can be found using this [filter](https://github.com/space-code/flare/milestones?state=closed&q=3.0.1).

### Uncategorized Changes
- Release `3.0.1`
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#62](https://github.com/space-code/flare/pull/62).
- Update `CHANGELOG`
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#61](https://github.com/space-code/flare/pull/61).
- Update Mocks
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#60](https://github.com/space-code/flare/pull/60).
- Implement Restoring Transactions
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#57](https://github.com/space-code/flare/pull/57).
- Bump `codecov` from 3.1.0 to 4.5.0
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#59](https://github.com/space-code/flare/pull/59).
- Bump rexml from 3.2.8 to 3.3.3
  - Contributed by [@dependabot[bot]](https://github.com/dependabot[bot]) in Pull Request [#53](https://github.com/space-code/flare/pull/53).
- Bump github.com/pointfreeco/swift-snapshot-testing from 1.17.2 to 1.17.4
  - Contributed by [@dependabot[bot]](https://github.com/dependabot[bot]) in Pull Request [#58](https://github.com/space-code/flare/pull/58).
- Bump github.com/pointfreeco/swift-snapshot-testing from 1.16.2 to 1.17.2
  - Contributed by [@dependabot[bot]](https://github.com/dependabot[bot]) in Pull Request [#52](https://github.com/space-code/flare/pull/52).
- Bump github.com/pointfreeco/swift-snapshot-testing from 1.16.1 to 1.16.2
  - Contributed by [@dependabot[bot]](https://github.com/dependabot[bot]) in Pull Request [#49](https://github.com/space-code/flare/pull/49).

## [3.0.0](https://github.com/space-code/flare/releases/tag/3.0.0)

Released on 2024-06-15. All issues associated with this milestone can be found using this [filter](https://github.com/space-code/flare/milestones?state=closed&q=3.0.0).

### Uncategorized Changes
- Release `3.0.0`
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#46](https://github.com/space-code/flare/pull/46).
- Update Snapshot Tests
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#48](https://github.com/space-code/flare/pull/48).
- Fix the Snapshot Tests
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#47](https://github.com/space-code/flare/pull/47).
- Update the Project Info
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#45](https://github.com/space-code/flare/pull/45).
- Implement Disabling of the Purchase Button
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#44](https://github.com/space-code/flare/pull/44).
- Bump github.com/pointfreeco/swift-snapshot-testing from 1.16.0 to 1.16.1
  - Contributed by [@dependabot[bot]](https://github.com/dependabot[bot]) in Pull Request [#43](https://github.com/space-code/flare/pull/43).
- Bump rexml from 3.2.6 to 3.2.8
  - Contributed by [@dependabot[bot]](https://github.com/dependabot[bot]) in Pull Request [#42](https://github.com/space-code/flare/pull/42).
- Bump github.com/pointfreeco/swift-snapshot-testing from 1.15.3 to 1.16.0
  - Contributed by [@dependabot[bot]](https://github.com/dependabot[bot]) in Pull Request [#41](https://github.com/space-code/flare/pull/41).
- Release Candidate `3.0.0` [#40]
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#40](https://github.com/space-code/flare/pull/40).
- Update `CHANGELOG.md`
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#39](https://github.com/space-code/flare/pull/39).
- Update `publish-pages.yml`
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#38](https://github.com/space-code/flare/pull/38).
- Implement the `FlareUI` documentation
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#33](https://github.com/space-code/flare/pull/33).
- Bump actions/deploy-pages from 1 to 4
  - Contributed by [@dependabot[bot]](https://github.com/dependabot[bot]) in Pull Request [#36](https://github.com/space-code/flare/pull/36).
- Bump actions/upload-pages-artifact from 1 to 3
  - Contributed by [@dependabot[bot]](https://github.com/dependabot[bot]) in Pull Request [#37](https://github.com/space-code/flare/pull/37).
- Bump actions/checkout from 2 to 4
  - Contributed by [@dependabot[bot]](https://github.com/dependabot[bot]) in Pull Request [#35](https://github.com/space-code/flare/pull/35).
- Bump github.com/pointfreeco/swift-snapshot-testing from 1.15.3 to 1.16.0
  - Contributed by [@dependabot[bot]](https://github.com/dependabot[bot]) in Pull Request [#32](https://github.com/space-code/flare/pull/32).
- Update `dependabot.yml`
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#34](https://github.com/space-code/flare/pull/34).
- Implement `FlareUI`
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#28](https://github.com/space-code/flare/pull/28).
- Fix Handling of Cancelling Operations
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#26](https://github.com/space-code/flare/pull/26).
- Implement asynchronous transaction completion
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#25](https://github.com/space-code/flare/pull/25).
- Implement switching to the main thread
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#24](https://github.com/space-code/flare/pull/24).
- Update the Documentation
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#23](https://github.com/space-code/flare/pull/23).
- Release Candidate `3.0.0`
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#22](https://github.com/space-code/flare/pull/22).
- Fix Branch
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#21](https://github.com/space-code/flare/pull/21).
- Bump `atomic` from 1.0.0 to 1.0.1
  - Contributed by [@dependabot[bot]](https://github.com/dependabot[bot]) in Pull Request [#20](https://github.com/space-code/flare/pull/20).
- Implement Products Caching Mechanism
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#19](https://github.com/space-code/flare/pull/19).
- Update the Documentation Page for Promotional Offers
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#18](https://github.com/space-code/flare/pull/18).
- Implement Logging
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#17](https://github.com/space-code/flare/pull/17).
- [WIP] Implement Promotional Offers
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#16](https://github.com/space-code/flare/pull/16).
- Add additional badges to `README.md`
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#15](https://github.com/space-code/flare/pull/15).
- Fix typos
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#14](https://github.com/space-code/flare/pull/14).
- Add files to comply with community standards
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#13](https://github.com/space-code/flare/pull/13).
- Implement typo checking
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#12](https://github.com/space-code/flare/pull/12).
- Build a documentation using `Docc`
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#11](https://github.com/space-code/flare/pull/11).
- Integrate the `StoreKit2` purchase method
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#10](https://github.com/space-code/flare/pull/10).
- Add badges for `Swift Version Compatibility` and `Platform Compatibility`
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#8](https://github.com/space-code/flare/pull/8).
- Integrate `danger`
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#7](https://github.com/space-code/flare/pull/7).
- [`StoreKit 2`]: Refunding Purchases Integration
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#6](https://github.com/space-code/flare/pull/6).
- Support `visionOS`
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#5](https://github.com/space-code/flare/pull/5).
- Update GitHub workflow
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#3](https://github.com/space-code/flare/pull/3).
- Swift Concurrency Support [#1]
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#1](https://github.com/space-code/flare/pull/1).

### New Contributors
* @dependabot[bot] made their first contribution in [#43](https://github.com/space-code/flare/pull/43)

## [2.0.0](https://github.com/space-code/flare/releases/tag/2.0.0)

Released on 2023-09-14. All issues associated with this milestone can be found using this [filter](https://github.com/space-code/flare/milestones?state=closed&q=2.0.0).

### Uncategorized Changes
- Release 2.0.0
  - Contributed by [@ns-vasilev](https://github.com/ns-vasilev) in Pull Request [#4](https://github.com/space-code/flare/pull/4).

[unreleased]: https://github.com/space-code/flare/compare/3.3.2..HEAD
[3.3.2]: https://github.com/space-code/flare/compare/3.3.1..3.3.2
[3.3.1]: https://github.com/space-code/flare/compare/3.3.0..3.3.1
[3.3.0]: https://github.com/space-code/flare/compare/3.2.0..3.3.0
[3.2.0]: https://github.com/space-code/flare/compare/3.1.0..3.2.0
[3.1.0]: https://github.com/space-code/flare/compare/3.0.2..3.1.0
[3.0.2]: https://github.com/space-code/flare/compare/3.0.1..3.0.2
[3.0.1]: https://github.com/space-code/flare/compare/3.0.0..3.0.1
[3.0.0]: https://github.com/space-code/flare/compare/2.0.0..3.0.0
[2.0.0]: https://github.com/space-code/flare/compare/1.0.0..2.0.0

