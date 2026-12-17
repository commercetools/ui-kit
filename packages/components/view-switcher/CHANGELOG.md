# @commercetools-uikit/view-switcher

## 20.6.9

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@20.6.9
  - @commercetools-uikit/accessible-button@20.6.9
  - @commercetools-uikit/utils@20.6.9

## 20.6.8

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@20.6.8
  - @commercetools-uikit/accessible-button@20.6.8
  - @commercetools-uikit/utils@20.6.8

## 20.6.7

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@20.6.7
  - @commercetools-uikit/accessible-button@20.6.7
  - @commercetools-uikit/utils@20.6.7

## 20.6.6

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@20.6.6
  - @commercetools-uikit/accessible-button@20.6.6
  - @commercetools-uikit/utils@20.6.6

## 20.6.5

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@20.6.5
  - @commercetools-uikit/accessible-button@20.6.5
  - @commercetools-uikit/utils@20.6.5

## 20.6.4

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@20.6.4
  - @commercetools-uikit/accessible-button@20.6.4
  - @commercetools-uikit/utils@20.6.4

## 20.6.3

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@20.6.3
  - @commercetools-uikit/accessible-button@20.6.3
  - @commercetools-uikit/utils@20.6.3

## 20.6.2

### Patch Changes

- [#3254](https://github.com/commercetools/ui-kit/pull/3254) [`3a050ee`](https://github.com/commercetools/ui-kit/commit/3a050ee02dd57f4d38fb38cec4d097bab2119830) Thanks [@misama-ct](https://github.com/misama-ct)! - fix: correct leaked type references in `Constraints`, `RadioInput`, and `ViewSwitcher` declarations

  Their published `.d.ts` referenced the aggregate `@commercetools-frontend/ui-kit`
  package, which isn't installed when you depend only on the granular
  `@commercetools-uikit/*` packages. That unresolved reference collapsed the
  affected prop types to `any`, surfacing as `TS7006` errors in strict
  TypeScript setups. The declarations now use in-package relative references, so
  the prop types resolve correctly. No component API or runtime behavior changed.

- Updated dependencies []:
  - @commercetools-uikit/design-system@20.6.2
  - @commercetools-uikit/accessible-button@20.6.2
  - @commercetools-uikit/utils@20.6.2

## 20.6.1

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@20.6.1
  - @commercetools-uikit/accessible-button@20.6.1
  - @commercetools-uikit/utils@20.6.1

## 20.6.0

### Minor Changes

- [#3239](https://github.com/commercetools/ui-kit/pull/3239) [`e20a65a`](https://github.com/commercetools/ui-kit/commit/e20a65a33890d72d949ab8643cc6d9f0e318370d) Thanks [@misama-ct](https://github.com/misama-ct)! - internal: package manager migrated from Yarn 3 to pnpm; no consumer-facing changes.

### Patch Changes

- [#3230](https://github.com/commercetools/ui-kit/pull/3230) [`31b0b6d`](https://github.com/commercetools/ui-kit/commit/31b0b6dab702f026478071101b273e0f637e037d) Thanks [@misama-ct](https://github.com/misama-ct)! - Security: bump lodash 4.17.23 → 4.18.1, immutable 4.3.7 → 4.3.8, dompurify 3.2.7 → 3.3.2

- Updated dependencies [[`e20a65a`](https://github.com/commercetools/ui-kit/commit/e20a65a33890d72d949ab8643cc6d9f0e318370d), [`31b0b6d`](https://github.com/commercetools/ui-kit/commit/31b0b6dab702f026478071101b273e0f637e037d)]:
  - @commercetools-uikit/accessible-button@20.6.0
  - @commercetools-uikit/design-system@20.6.0
  - @commercetools-uikit/utils@20.6.0

## 20.5.0

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@20.5.0
  - @commercetools-uikit/accessible-button@20.5.0
  - @commercetools-uikit/utils@20.5.0

## 20.4.0

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@20.4.0
  - @commercetools-uikit/accessible-button@20.4.0
  - @commercetools-uikit/utils@20.4.0

## 20.3.1

### Patch Changes

- [#3198](https://github.com/commercetools/ui-kit/pull/3198) [`4e4736f`](https://github.com/commercetools/ui-kit/commit/4e4736f7a14b629374e8ae6c3c08a15430ee7967) Thanks [@jaikumar-tj](https://github.com/jaikumar-tj)! - Adopt trusted publishing on NPM

- Updated dependencies [[`4e4736f`](https://github.com/commercetools/ui-kit/commit/4e4736f7a14b629374e8ae6c3c08a15430ee7967)]:
  - @commercetools-uikit/design-system@20.3.1
  - @commercetools-uikit/accessible-button@20.3.1
  - @commercetools-uikit/utils@20.3.1

## 20.3.0

### Patch Changes

- [#3157](https://github.com/commercetools/ui-kit/pull/3157) [`681eff5`](https://github.com/commercetools/ui-kit/commit/681eff5141dd535b9523eebde86b82fd16c51e18) Thanks [@renovate](https://github.com/apps/renovate)! - Update all minor version dependency updates, see https://github.com/commercetools/ui-kit/pull/3157"

- Updated dependencies [[`7de2dde`](https://github.com/commercetools/ui-kit/commit/7de2dde24174097814b0b1cbebef90297f6b4171), [`681eff5`](https://github.com/commercetools/ui-kit/commit/681eff5141dd535b9523eebde86b82fd16c51e18)]:
  - @commercetools-uikit/design-system@20.3.0
  - @commercetools-uikit/accessible-button@20.3.0
  - @commercetools-uikit/utils@20.3.0

## 20.2.3

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@20.2.3
  - @commercetools-uikit/accessible-button@20.2.3
  - @commercetools-uikit/utils@20.2.3

## 20.2.2

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@20.2.2
  - @commercetools-uikit/accessible-button@20.2.2
  - @commercetools-uikit/utils@20.2.2

## 20.2.1

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@20.2.1
  - @commercetools-uikit/accessible-button@20.2.1
  - @commercetools-uikit/utils@20.2.1

## 20.2.0

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@20.2.0
  - @commercetools-uikit/accessible-button@20.2.0
  - @commercetools-uikit/utils@20.2.0

## 20.1.0

### Patch Changes

- [#3096](https://github.com/commercetools/ui-kit/pull/3096) [`9b381db`](https://github.com/commercetools/ui-kit/commit/9b381dbbd59cd20afa2330ef4013ccddf1bb27a3) Thanks [@renovate](https://github.com/apps/renovate)! - Update dependencies to most recent minor versions, see https://github.com/commercetools/ui-kit/pull/3096

- Updated dependencies [[`9b381db`](https://github.com/commercetools/ui-kit/commit/9b381dbbd59cd20afa2330ef4013ccddf1bb27a3)]:
  - @commercetools-uikit/accessible-button@20.1.0
  - @commercetools-uikit/utils@20.1.0
  - @commercetools-uikit/design-system@20.1.0

## 20.0.0

### Major Changes

- [#3034](https://github.com/commercetools/ui-kit/pull/3034) [`131fa5f`](https://github.com/commercetools/ui-kit/commit/131fa5fee2792bc817fcf043b6e5c3f5ff4f1221) Thanks [@ByronDWall](https://github.com/ByronDWall)! - Upgrade UI Kit to React 19.

  From this version onwards, this is the minimum version an application using this library should be using.

### Patch Changes

- Updated dependencies [[`131fa5f`](https://github.com/commercetools/ui-kit/commit/131fa5fee2792bc817fcf043b6e5c3f5ff4f1221)]:
  - @commercetools-uikit/accessible-button@20.0.0
  - @commercetools-uikit/utils@20.0.0
  - @commercetools-uikit/design-system@20.0.0

## 19.26.0

### Patch Changes

- Updated dependencies [[`e8ab174`](https://github.com/commercetools/ui-kit/commit/e8ab174902d4df4e5cc52453444cabd2a2e923d1)]:
  - @commercetools-uikit/design-system@19.26.0
  - @commercetools-uikit/accessible-button@19.26.0
  - @commercetools-uikit/utils@19.26.0

## 19.25.1

### Patch Changes

- Updated dependencies [[`1b8ae16`](https://github.com/commercetools/ui-kit/commit/1b8ae1616089f44b50b55fe9def3daa62bbbc65f)]:
  - @commercetools-uikit/utils@19.25.1
  - @commercetools-uikit/accessible-button@19.25.1
  - @commercetools-uikit/design-system@19.25.1

## 19.25.0

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@19.25.0
  - @commercetools-uikit/accessible-button@19.25.0
  - @commercetools-uikit/utils@19.25.0

## 19.24.0

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@19.24.0
  - @commercetools-uikit/accessible-button@19.24.0
  - @commercetools-uikit/utils@19.24.0

## 19.23.0

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@19.23.0
  - @commercetools-uikit/accessible-button@19.23.0
  - @commercetools-uikit/utils@19.23.0

## 19.22.7

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@19.22.7
  - @commercetools-uikit/accessible-button@19.22.7
  - @commercetools-uikit/utils@19.22.7

## 19.22.6

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@19.22.6
  - @commercetools-uikit/accessible-button@19.22.6
  - @commercetools-uikit/utils@19.22.6

## 19.22.5

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@19.22.5
  - @commercetools-uikit/accessible-button@19.22.5
  - @commercetools-uikit/utils@19.22.5

## 19.22.4

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@19.22.4
  - @commercetools-uikit/accessible-button@19.22.4
  - @commercetools-uikit/utils@19.22.4

## 19.22.3

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@19.22.3
  - @commercetools-uikit/accessible-button@19.22.3
  - @commercetools-uikit/utils@19.22.3

## 19.22.2

### Patch Changes

- [#3046](https://github.com/commercetools/ui-kit/pull/3046) [`e905906`](https://github.com/commercetools/ui-kit/commit/e90590656359a5aa158c0494ae8ea9769af404df) Thanks [@misama-ct](https://github.com/misama-ct)! - Improved ViewSwitcher with enhanced type safety, updated display names, simplified logic, and refined documentation.

- Updated dependencies []:
  - @commercetools-uikit/design-system@19.22.2
  - @commercetools-uikit/accessible-button@19.22.2
  - @commercetools-uikit/utils@19.22.2

## 19.22.1

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@19.22.1
  - @commercetools-uikit/accessible-button@19.22.1
  - @commercetools-uikit/utils@19.22.1

## 19.22.0

### Patch Changes

- Updated dependencies [[`22c290f`](https://github.com/commercetools/ui-kit/commit/22c290f75144ee60e4121f388a17f0fccd6315df)]:
  - @commercetools-uikit/design-system@19.22.0
  - @commercetools-uikit/accessible-button@19.22.0
  - @commercetools-uikit/utils@19.22.0

## 19.21.0

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@19.21.0
  - @commercetools-uikit/accessible-button@19.21.0
  - @commercetools-uikit/utils@19.21.0

## 19.20.1

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@19.20.1
  - @commercetools-uikit/accessible-button@19.20.1
  - @commercetools-uikit/utils@19.20.1

## 19.20.0

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@19.20.0
  - @commercetools-uikit/accessible-button@19.20.0
  - @commercetools-uikit/utils@19.20.0

## 19.19.0

### Patch Changes

- Updated dependencies [[`7b1a6ce`](https://github.com/commercetools/ui-kit/commit/7b1a6cedff51db8bbecddab241f516490ee37428)]:
  - @commercetools-uikit/design-system@19.19.0
  - @commercetools-uikit/accessible-button@19.19.0
  - @commercetools-uikit/utils@19.19.0

## 19.18.0

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@19.18.0
  - @commercetools-uikit/accessible-button@19.18.0
  - @commercetools-uikit/utils@19.18.0

## 19.17.1

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@19.17.1
  - @commercetools-uikit/accessible-button@19.17.1
  - @commercetools-uikit/utils@19.17.1

## 19.17.0

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@19.17.0
  - @commercetools-uikit/accessible-button@19.17.0
  - @commercetools-uikit/utils@19.17.0

## 19.16.0

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@19.16.0
  - @commercetools-uikit/accessible-button@19.16.0
  - @commercetools-uikit/utils@19.16.0

## 19.15.0

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@19.15.0
  - @commercetools-uikit/accessible-button@19.15.0
  - @commercetools-uikit/utils@19.15.0

## 19.14.0

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@19.14.0
  - @commercetools-uikit/accessible-button@19.14.0
  - @commercetools-uikit/utils@19.14.0

## 19.13.0

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@19.13.0
  - @commercetools-uikit/accessible-button@19.13.0
  - @commercetools-uikit/utils@19.13.0

## 19.12.1

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@19.12.1
  - @commercetools-uikit/accessible-button@19.12.1
  - @commercetools-uikit/utils@19.12.1

## 19.12.0

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@19.12.0
  - @commercetools-uikit/accessible-button@19.12.0
  - @commercetools-uikit/utils@19.12.0

## 19.11.0

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@19.11.0
  - @commercetools-uikit/accessible-button@19.11.0
  - @commercetools-uikit/utils@19.11.0

## 19.10.0

### Patch Changes

- [#2874](https://github.com/commercetools/ui-kit/pull/2874) [`d8f13af`](https://github.com/commercetools/ui-kit/commit/d8f13aff1709c5d0a7f5592200aefab4e05be92b) Thanks [@emmenko](https://github.com/emmenko)! - Keep JS comments in type declarations

- Updated dependencies [[`82e5e2a`](https://github.com/commercetools/ui-kit/commit/82e5e2a85ca0f37a9e9d8bb42a0a6673dc64646d), [`d8f13af`](https://github.com/commercetools/ui-kit/commit/d8f13aff1709c5d0a7f5592200aefab4e05be92b)]:
  - @commercetools-uikit/design-system@19.10.0
  - @commercetools-uikit/accessible-button@19.10.0
  - @commercetools-uikit/utils@19.10.0

## 19.9.0

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@19.9.0
  - @commercetools-uikit/accessible-button@19.9.0
  - @commercetools-uikit/utils@19.9.0

## 19.8.0

### Patch Changes

- Updated dependencies [[`906f579`](https://github.com/commercetools/ui-kit/commit/906f579854795733d4df2f80a4b970857af0fb32)]:
  - @commercetools-uikit/accessible-button@19.8.0
  - @commercetools-uikit/design-system@19.8.0
  - @commercetools-uikit/utils@19.8.0

## 19.7.0

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@19.7.0
  - @commercetools-uikit/accessible-button@19.7.0
  - @commercetools-uikit/utils@19.7.0

## 19.6.0

### Patch Changes

- Updated dependencies [[`f09213e`](https://github.com/commercetools/ui-kit/commit/f09213e1836b68fef1982503adabb3576f195a54), [`061fe2a`](https://github.com/commercetools/ui-kit/commit/061fe2a32d78a7b845314735ef5de528c8104d0a)]:
  - @commercetools-uikit/design-system@19.6.0
  - @commercetools-uikit/accessible-button@19.6.0
  - @commercetools-uikit/utils@19.6.0

## 19.5.0

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@19.5.0
  - @commercetools-uikit/accessible-button@19.5.0
  - @commercetools-uikit/utils@19.5.0

## 19.4.0

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@19.4.0
  - @commercetools-uikit/accessible-button@19.4.0
  - @commercetools-uikit/utils@19.4.0

## 19.3.1

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@19.3.1
  - @commercetools-uikit/accessible-button@19.3.1
  - @commercetools-uikit/utils@19.3.1

## 19.3.0

### Patch Changes

- Updated dependencies [[`a0626f7`](https://github.com/commercetools/ui-kit/commit/a0626f7de81e3a76bea227bdfb3038ad5339a57a)]:
  - @commercetools-uikit/design-system@19.3.0
  - @commercetools-uikit/accessible-button@19.3.0
  - @commercetools-uikit/utils@19.3.0

## 19.2.0

### Minor Changes

- [#2785](https://github.com/commercetools/ui-kit/pull/2785) [`3a47d4a`](https://github.com/commercetools/ui-kit/commit/3a47d4a673b4642c7a697eef85afbc41ca6cc526) Thanks [@ddouglasz](https://github.com/ddouglasz)! - Remove unused old theme and token reference

### Patch Changes

- Updated dependencies [[`3a47d4a`](https://github.com/commercetools/ui-kit/commit/3a47d4a673b4642c7a697eef85afbc41ca6cc526)]:
  - @commercetools-uikit/accessible-button@19.2.0
  - @commercetools-uikit/utils@19.2.0
  - @commercetools-uikit/design-system@19.2.0

## 19.1.0

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@19.1.0
  - @commercetools-uikit/accessible-button@19.1.0
  - @commercetools-uikit/utils@19.1.0

## 19.0.0

### Minor Changes

- [#2751](https://github.com/commercetools/ui-kit/pull/2751) [`12f5f87`](https://github.com/commercetools/ui-kit/commit/12f5f8756ccf88b2bfc0d4059b38752e60048d0b) Thanks [@ddouglasz](https://github.com/ddouglasz)! - Fix viewswitcher border radius

### Patch Changes

- Updated dependencies [[`e694890`](https://github.com/commercetools/ui-kit/commit/e6948907bb40315a3cfe3a6be5508dd9cc72807c)]:
  - @commercetools-uikit/design-system@19.0.0
  - @commercetools-uikit/accessible-button@19.0.0
  - @commercetools-uikit/utils@19.0.0

## 18.5.0

### Minor Changes

- [#2742](https://github.com/commercetools/ui-kit/pull/2742) [`96dbded`](https://github.com/commercetools/ui-kit/commit/96dbded975ad3abde9366998c87d613ab1f17546) Thanks [@kark](https://github.com/kark)! - Styling adjustments related to the upcoming new colours schema.

### Patch Changes

- Updated dependencies [[`96dbded`](https://github.com/commercetools/ui-kit/commit/96dbded975ad3abde9366998c87d613ab1f17546)]:
  - @commercetools-uikit/design-system@18.5.0
  - @commercetools-uikit/accessible-button@18.5.0
  - @commercetools-uikit/utils@18.5.0

## 18.4.0

### Patch Changes

- Updated dependencies [[`dd36868`](https://github.com/commercetools/ui-kit/commit/dd368687280284ee49801aaf3f1a61adb8e575d5)]:
  - @commercetools-uikit/design-system@18.4.0
  - @commercetools-uikit/accessible-button@18.4.0
  - @commercetools-uikit/utils@18.4.0

## 18.3.0

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@18.3.0
  - @commercetools-uikit/accessible-button@18.3.0
  - @commercetools-uikit/utils@18.3.0

## 18.2.0

### Minor Changes

- [#2720](https://github.com/commercetools/ui-kit/pull/2720) [`5518760`](https://github.com/commercetools/ui-kit/commit/5518760cc2ba912312386aa370ec2b5c281c5377) Thanks [@kark](https://github.com/kark)! - Implement updated color scheme across all UI-kit components

### Patch Changes

- Updated dependencies [[`5518760`](https://github.com/commercetools/ui-kit/commit/5518760cc2ba912312386aa370ec2b5c281c5377)]:
  - @commercetools-uikit/design-system@18.2.0
  - @commercetools-uikit/accessible-button@18.2.0
  - @commercetools-uikit/utils@18.2.0

## 18.1.0

### Patch Changes

- Updated dependencies [[`78d878c`](https://github.com/commercetools/ui-kit/commit/78d878cdb62bf46e1596f0df72fc6871a847ecb9)]:
  - @commercetools-uikit/design-system@18.1.0
  - @commercetools-uikit/accessible-button@18.1.0
  - @commercetools-uikit/utils@18.1.0

## 18.0.0

### Minor Changes

- [#2703](https://github.com/commercetools/ui-kit/pull/2703) [`c029c7c`](https://github.com/commercetools/ui-kit/commit/c029c7cc9f8f96b01089822b54405ebc8fedb9d6) Thanks [@CarlosCortizasCT](https://github.com/CarlosCortizasCT)! - Update design tokens usage.

### Patch Changes

- Updated dependencies [[`c029c7c`](https://github.com/commercetools/ui-kit/commit/c029c7cc9f8f96b01089822b54405ebc8fedb9d6), [`c029c7c`](https://github.com/commercetools/ui-kit/commit/c029c7cc9f8f96b01089822b54405ebc8fedb9d6), [`568c28e`](https://github.com/commercetools/ui-kit/commit/568c28ef90c5b7f97d1cc37a1a402cfe6f001c45), [`db371ba`](https://github.com/commercetools/ui-kit/commit/db371bab2237b82035a227af3d9227926448cb99)]:
  - @commercetools-uikit/accessible-button@18.0.0
  - @commercetools-uikit/design-system@18.0.0
  - @commercetools-uikit/utils@18.0.0

## 17.1.0

### Patch Changes

- Updated dependencies [[`3425f6c`](https://github.com/commercetools/ui-kit/commit/3425f6c371e2b386d60aa04c97ca8ffbf43f6cb1)]:
  - @commercetools-uikit/design-system@17.1.0
  - @commercetools-uikit/accessible-button@17.1.0
  - @commercetools-uikit/utils@17.1.0

## 17.0.1

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@17.0.1
  - @commercetools-uikit/accessible-button@17.0.1
  - @commercetools-uikit/utils@17.0.1

## 17.0.0

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@17.0.0
  - @commercetools-uikit/accessible-button@17.0.0
  - @commercetools-uikit/utils@17.0.0

## 16.12.1

### Patch Changes

- Updated dependencies [[`e7981d960`](https://github.com/commercetools/ui-kit/commit/e7981d960919a5de7e59470ae5ecc33d308c1e9b)]:
  - @commercetools-uikit/design-system@16.12.1
  - @commercetools-uikit/accessible-button@16.12.1
  - @commercetools-uikit/utils@16.12.1

## 16.12.0

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@16.12.0
  - @commercetools-uikit/accessible-button@16.12.0
  - @commercetools-uikit/utils@16.12.0

## 16.11.0

### Patch Changes

- Updated dependencies [[`36ab2f477`](https://github.com/commercetools/ui-kit/commit/36ab2f477f16b3b348a481be40a9e5f0968c1e38)]:
  - @commercetools-uikit/design-system@16.11.0
  - @commercetools-uikit/accessible-button@16.11.0
  - @commercetools-uikit/utils@16.11.0

## 16.10.0

### Patch Changes

- Updated dependencies [[`6e53b7a63`](https://github.com/commercetools/ui-kit/commit/6e53b7a63289f00e6ecd522eac917c20ca31ac70)]:
  - @commercetools-uikit/design-system@16.10.0
  - @commercetools-uikit/accessible-button@16.10.0
  - @commercetools-uikit/utils@16.10.0

## 16.9.0

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@16.9.0
  - @commercetools-uikit/accessible-button@16.9.0
  - @commercetools-uikit/utils@16.9.0

## 16.8.0

### Patch Changes

- Updated dependencies [[`1713d8450`](https://github.com/commercetools/ui-kit/commit/1713d8450b9230f197421e97a905754e35fe08f7), [`31c790812`](https://github.com/commercetools/ui-kit/commit/31c7908124bbe95ffc5272a013a87793cc5b0a0d), [`1112bdf5a`](https://github.com/commercetools/ui-kit/commit/1112bdf5a26dcd2bab76172d03a7314365a930ba), [`fbd12e273`](https://github.com/commercetools/ui-kit/commit/fbd12e2738b8156e7b783103497cd90e41a229dd), [`f69f39684`](https://github.com/commercetools/ui-kit/commit/f69f396843708a5c00dea7059a3f45ac5f1985c9)]:
  - @commercetools-uikit/design-system@16.8.0
  - @commercetools-uikit/accessible-button@16.8.0
  - @commercetools-uikit/utils@16.8.0

## 16.7.5

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@16.7.5
  - @commercetools-uikit/accessible-button@16.7.5
  - @commercetools-uikit/utils@16.7.5

## 16.7.4

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@16.7.4
  - @commercetools-uikit/accessible-button@16.7.4
  - @commercetools-uikit/utils@16.7.4

## 16.7.3

### Patch Changes

- Updated dependencies [[`9cfdcbb22`](https://github.com/commercetools/ui-kit/commit/9cfdcbb2272e16677056f0aebe812ad6caf18ff7)]:
  - @commercetools-uikit/design-system@16.7.3
  - @commercetools-uikit/accessible-button@16.7.3
  - @commercetools-uikit/utils@16.7.3

## 16.7.2

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@16.7.2
  - @commercetools-uikit/accessible-button@16.7.2
  - @commercetools-uikit/utils@16.7.2

## 16.7.1

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@16.7.1
  - @commercetools-uikit/accessible-button@16.7.1
  - @commercetools-uikit/utils@16.7.1

## 16.7.0

### Patch Changes

- Updated dependencies [[`be20cc204`](https://github.com/commercetools/ui-kit/commit/be20cc2045128dcabd96e86b7979c22540d260c9)]:
  - @commercetools-uikit/design-system@16.7.0
  - @commercetools-uikit/accessible-button@16.7.0
  - @commercetools-uikit/utils@16.7.0

## 16.6.1

### Patch Changes

- Updated dependencies [[`27c002aad`](https://github.com/commercetools/ui-kit/commit/27c002aadf38ffbc5d827c425f239d46dfa71b7f)]:
  - @commercetools-uikit/design-system@16.6.1
  - @commercetools-uikit/accessible-button@16.6.1
  - @commercetools-uikit/utils@16.6.1

## 16.6.0

### Patch Changes

- [#2559](https://github.com/commercetools/ui-kit/pull/2559) [`2fde27808`](https://github.com/commercetools/ui-kit/commit/2fde27808abbf0850d0c901889c649b76d3c3bad) Thanks [@dependabot](https://github.com/apps/dependabot)! - Updated [semver](https://github.com/npm/node-semver) dependency.

- [#2557](https://github.com/commercetools/ui-kit/pull/2557) [`af871d072`](https://github.com/commercetools/ui-kit/commit/af871d0726c8aeae14f0563d73147512ea9e96ae) Thanks [@dependabot](https://github.com/apps/dependabot)! - Update [semver](https://github.com/salesforce/tough-cookie) dependency.

- Updated dependencies [[`0697dc48c`](https://github.com/commercetools/ui-kit/commit/0697dc48c6dfa858bcc7f2fabd841711a20795fa), [`2fde27808`](https://github.com/commercetools/ui-kit/commit/2fde27808abbf0850d0c901889c649b76d3c3bad), [`af871d072`](https://github.com/commercetools/ui-kit/commit/af871d0726c8aeae14f0563d73147512ea9e96ae), [`ea757c503`](https://github.com/commercetools/ui-kit/commit/ea757c503af763a845d9ae8c4370c94bd77dd9ab)]:
  - @commercetools-uikit/design-system@16.6.0
  - @commercetools-uikit/accessible-button@16.6.0
  - @commercetools-uikit/utils@16.6.0

## 16.5.0

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@16.5.0
  - @commercetools-uikit/accessible-button@16.5.0
  - @commercetools-uikit/utils@16.5.0

## 16.4.1

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@16.4.1
  - @commercetools-uikit/accessible-button@16.4.1
  - @commercetools-uikit/utils@16.4.1

## 16.4.0

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@16.4.0
  - @commercetools-uikit/accessible-button@16.4.0
  - @commercetools-uikit/utils@16.4.0

## 16.3.0

### Patch Changes

- Updated dependencies [[`767267936`](https://github.com/commercetools/ui-kit/commit/767267936f2900f08e94d19811cbe6b8f8c9cbd7), [`0105a8b4a`](https://github.com/commercetools/ui-kit/commit/0105a8b4af8e214e586ab1e69aae3daf879c4a5a)]:
  - @commercetools-uikit/design-system@16.3.0
  - @commercetools-uikit/accessible-button@16.3.0
  - @commercetools-uikit/utils@16.3.0

## 16.2.1

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@16.2.1
  - @commercetools-uikit/accessible-button@16.2.1
  - @commercetools-uikit/utils@16.2.1

## 16.2.0

### Patch Changes

- Updated dependencies [[`c3a505a94`](https://github.com/commercetools/ui-kit/commit/c3a505a941958e095799db6f9eab02a872b9b0fd)]:
  - @commercetools-uikit/design-system@16.2.0
  - @commercetools-uikit/accessible-button@16.2.0
  - @commercetools-uikit/utils@16.2.0

## 16.1.1

### Patch Changes

- Updated dependencies [[`251c0dd89`](https://github.com/commercetools/ui-kit/commit/251c0dd89dc9d2228ffe23f05e25178ec3662f45)]:
  - @commercetools-uikit/design-system@16.1.1
  - @commercetools-uikit/accessible-button@16.1.1
  - @commercetools-uikit/utils@16.1.1

## 16.1.0

### Patch Changes

- Updated dependencies [[`9ec1a6f9a`](https://github.com/commercetools/ui-kit/commit/9ec1a6f9a72ccb08a8d058396db48a6347861887), [`cd36078fa`](https://github.com/commercetools/ui-kit/commit/cd36078fa6f1bf83bd1be03035d916298ad6038e)]:
  - @commercetools-uikit/design-system@16.1.0
  - @commercetools-uikit/utils@16.1.0
  - @commercetools-uikit/accessible-button@16.1.0

## 16.0.0

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@16.0.0
  - @commercetools-uikit/accessible-button@16.0.0
  - @commercetools-uikit/utils@16.0.0

## 15.15.1

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@15.15.1
  - @commercetools-uikit/accessible-button@15.15.1
  - @commercetools-uikit/utils@15.15.1

## 15.15.0

### Patch Changes

- Updated dependencies [[`def5354db`](https://github.com/commercetools/ui-kit/commit/def5354db2c351e4f035d395de44c0666f0a92d1), [`ee66b4b6d`](https://github.com/commercetools/ui-kit/commit/ee66b4b6db56b2fbef54f9196de5b66645af7d84), [`b9f80bf64`](https://github.com/commercetools/ui-kit/commit/b9f80bf64a5a483bfd93c5d8e856fcd587ced281)]:
  - @commercetools-uikit/design-system@15.15.0
  - @commercetools-uikit/accessible-button@15.15.0
  - @commercetools-uikit/utils@15.15.0

## 15.14.3

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@15.14.3
  - @commercetools-uikit/accessible-button@15.14.3
  - @commercetools-uikit/utils@15.14.3

## 15.14.2

### Patch Changes

- [#2467](https://github.com/commercetools/ui-kit/pull/2467) [`56ce7921d`](https://github.com/commercetools/ui-kit/commit/56ce7921db35ec34ba83f4b65b2c1e777e1b0b54) Thanks [@CarlosCortizasCT](https://github.com/CarlosCortizasCT)! - Refactored the way we export Typescript definitions as there was an issue with generic types.

- Updated dependencies [[`56ce7921d`](https://github.com/commercetools/ui-kit/commit/56ce7921db35ec34ba83f4b65b2c1e777e1b0b54)]:
  - @commercetools-uikit/accessible-button@15.14.2
  - @commercetools-uikit/design-system@15.14.2
  - @commercetools-uikit/utils@15.14.2

## 15.14.1

### Patch Changes

- Updated dependencies [[`8fb88a98d`](https://github.com/commercetools/ui-kit/commit/8fb88a98da1b2267d05e14c1b65f99569df06974)]:
  - @commercetools-uikit/design-system@15.14.1
  - @commercetools-uikit/accessible-button@15.14.1
  - @commercetools-uikit/utils@15.14.1

## 15.14.0

### Patch Changes

- [#2429](https://github.com/commercetools/ui-kit/pull/2429) [`4c2501b92`](https://github.com/commercetools/ui-kit/commit/4c2501b92dc41777b45bb5c99b4f15cc4e08f224) Thanks [@ddouglasz](https://github.com/ddouglasz)! - Export component props typescript definition for uikit components. This will give users access to the Typescript definitions for the components props.

- Updated dependencies [[`12d05bc50`](https://github.com/commercetools/ui-kit/commit/12d05bc502490f271e4255463f2e226af24387bd), [`500ba82ca`](https://github.com/commercetools/ui-kit/commit/500ba82ca036c73b4bb3892b5c9b607eb22465bb), [`44a6d6a4e`](https://github.com/commercetools/ui-kit/commit/44a6d6a4ec63a058c6329f52868894fa95810b59), [`4c2501b92`](https://github.com/commercetools/ui-kit/commit/4c2501b92dc41777b45bb5c99b4f15cc4e08f224)]:
  - @commercetools-uikit/design-system@15.14.0
  - @commercetools-uikit/accessible-button@15.14.0
  - @commercetools-uikit/utils@15.14.0

## 15.13.2

### Patch Changes

- Updated dependencies [[`29964960c`](https://github.com/commercetools/ui-kit/commit/29964960c78206aa7b766b2a173f46f0743d8b5c), [`9a1fe4877`](https://github.com/commercetools/ui-kit/commit/9a1fe4877cc429e0b1c4f7dfe1ca89aeec9d75d2), [`e539cb497`](https://github.com/commercetools/ui-kit/commit/e539cb497ae74a2f557b8fdad3656f2814229aca)]:
  - @commercetools-uikit/design-system@15.13.2
  - @commercetools-uikit/accessible-button@15.13.2
  - @commercetools-uikit/utils@15.13.2

## 15.13.1

### Patch Changes

- Updated dependencies [[`5e3708319`](https://github.com/commercetools/ui-kit/commit/5e37083198755a7b94a77d0c4c843e5609d5f2d0)]:
  - @commercetools-uikit/design-system@15.13.1
  - @commercetools-uikit/accessible-button@15.13.1
  - @commercetools-uikit/utils@15.13.1

## 15.13.0

### Patch Changes

- Updated dependencies [[`884d209e8`](https://github.com/commercetools/ui-kit/commit/884d209e81f6965fb4c12d90b4a20fb3d0b7a4d0), [`6fb466f4d`](https://github.com/commercetools/ui-kit/commit/6fb466f4d59667ccb5731a46692bf54e3e4f19c8), [`8530369b3`](https://github.com/commercetools/ui-kit/commit/8530369b3e84bc108e318f9ec73711cea9af13f0)]:
  - @commercetools-uikit/design-system@15.13.0
  - @commercetools-uikit/utils@15.13.0
  - @commercetools-uikit/accessible-button@15.13.0

## 15.12.0

### Patch Changes

- [#2419](https://github.com/commercetools/ui-kit/pull/2419) [`3ed7853ce`](https://github.com/commercetools/ui-kit/commit/3ed7853ce5a59c20c347450d1f0190e996d43f9f) Thanks [@emmenko](https://github.com/emmenko)! - Update dependencies

- Updated dependencies [[`3ed7853ce`](https://github.com/commercetools/ui-kit/commit/3ed7853ce5a59c20c347450d1f0190e996d43f9f), [`6e0ade9bb`](https://github.com/commercetools/ui-kit/commit/6e0ade9bb909e09bb40e7804b88e06f2f8f7e6d0), [`d57bb956d`](https://github.com/commercetools/ui-kit/commit/d57bb956d529ddc8f328e3189901b680f6d2b296), [`b1a12348e`](https://github.com/commercetools/ui-kit/commit/b1a12348e79188cc62e3ac5d7fb6c7f464f34dec)]:
  - @commercetools-uikit/accessible-button@15.12.0
  - @commercetools-uikit/utils@15.12.0
  - @commercetools-uikit/design-system@15.12.0

## 15.11.2

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@15.11.2
  - @commercetools-uikit/accessible-button@15.11.2
  - @commercetools-uikit/utils@15.11.2

## 15.11.1

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@15.11.1
  - @commercetools-uikit/accessible-button@15.11.1
  - @commercetools-uikit/utils@15.11.1

## 15.11.0

### Patch Changes

- [#2394](https://github.com/commercetools/ui-kit/pull/2394) [`5531d20ca`](https://github.com/commercetools/ui-kit/commit/5531d20cac0dbcc624ab6cdfa4b69ede701bcd42) Thanks [@CarlosCortizasCT](https://github.com/CarlosCortizasCT)! - Update `ViewSwitcher.Button` component to allow using it without text and just an icon.

  Its `children` prop is now optional.
  It also has a new optional property called `label` to be used in this use case to have an accessible label for the button.

- Updated dependencies [[`5a4670f37`](https://github.com/commercetools/ui-kit/commit/5a4670f3777a77fa43ca2067f61e5063f6eb34fa), [`a527b20f3`](https://github.com/commercetools/ui-kit/commit/a527b20f3fbbf2aafd4f4c36d24f901ef53763d3), [`6fe1cc47f`](https://github.com/commercetools/ui-kit/commit/6fe1cc47f5c45389d9f497267bc860223c81589b)]:
  - @commercetools-uikit/design-system@15.11.0
  - @commercetools-uikit/accessible-button@15.11.0
  - @commercetools-uikit/utils@15.11.0

## 15.10.0

### Patch Changes

- [#2390](https://github.com/commercetools/ui-kit/pull/2390) [`6d4075b75`](https://github.com/commercetools/ui-kit/commit/6d4075b754029eda6b54d2b9a2845fbddbb6faa7) Thanks [@Rhotimee](https://github.com/Rhotimee)! - Add new design tokens for `ViewSwitcher` component

- Updated dependencies [[`1926e229d`](https://github.com/commercetools/ui-kit/commit/1926e229da10a13be9f9e8b9da9331418f0c7e39), [`2937a74d0`](https://github.com/commercetools/ui-kit/commit/2937a74d0d5f669e8cc74af571b330bac6a038ee), [`ff410e358`](https://github.com/commercetools/ui-kit/commit/ff410e358dcce1eb0c30a873969765c9adadcbd3), [`64aab564d`](https://github.com/commercetools/ui-kit/commit/64aab564d2e66ecf7841b8e4b0cdb2d357d54ff6), [`6d4075b75`](https://github.com/commercetools/ui-kit/commit/6d4075b754029eda6b54d2b9a2845fbddbb6faa7)]:
  - @commercetools-uikit/design-system@15.10.0
  - @commercetools-uikit/accessible-button@15.10.0
  - @commercetools-uikit/utils@15.10.0

## 15.9.0

### Patch Changes

- Updated dependencies [[`3647dbbc0`](https://github.com/commercetools/ui-kit/commit/3647dbbc0fd00b51536474631e8dcb15795e69ff), [`f2171bf37`](https://github.com/commercetools/ui-kit/commit/f2171bf373a1e001f20f8ef59286d126af508808), [`ae3c97a59`](https://github.com/commercetools/ui-kit/commit/ae3c97a59c9b63a77ea006ad3022399642b7ac20), [`251e3bc4e`](https://github.com/commercetools/ui-kit/commit/251e3bc4e1b4496c02721f986a05b4fa86596610), [`825788e93`](https://github.com/commercetools/ui-kit/commit/825788e934a73f722c04eb0784c7e13199bd23d7), [`0276b8dbc`](https://github.com/commercetools/ui-kit/commit/0276b8dbc5778ec6e37922835448d76ae314332e), [`e8fdf8925`](https://github.com/commercetools/ui-kit/commit/e8fdf8925e75214ad3c07f12d8ac218a64e3818d)]:
  - @commercetools-uikit/design-system@15.9.0
  - @commercetools-uikit/accessible-button@15.9.0
  - @commercetools-uikit/utils@15.9.0

## 15.8.0

### Patch Changes

- Updated dependencies [[`806754794`](https://github.com/commercetools/ui-kit/commit/806754794ba1afd0c43370da125d6b4163123814), [`9701afa72`](https://github.com/commercetools/ui-kit/commit/9701afa729b83e5ee0064d0fc12ca73c59c91813)]:
  - @commercetools-uikit/design-system@15.8.0
  - @commercetools-uikit/accessible-button@15.8.0
  - @commercetools-uikit/utils@15.8.0

## 15.7.0

### Patch Changes

- Updated dependencies [[`42d9ea5a2`](https://github.com/commercetools/ui-kit/commit/42d9ea5a251c1fac374c819f17438fbaa254260b), [`5ba1b2bb4`](https://github.com/commercetools/ui-kit/commit/5ba1b2bb486e94981da3a226a72a23957402c3f5), [`8f467aa28`](https://github.com/commercetools/ui-kit/commit/8f467aa283c5888aa55755a2b3e2c549c0d4222a)]:
  - @commercetools-uikit/design-system@15.7.0
  - @commercetools-uikit/accessible-button@15.7.0
  - @commercetools-uikit/utils@15.7.0

## 15.6.0

### Patch Changes

- [#2346](https://github.com/commercetools/ui-kit/pull/2346) [`f33e1107a`](https://github.com/commercetools/ui-kit/commit/f33e1107a0e0cb3eb12fbcfeec848db00e1334b4) Thanks [@CarlosCortizasCT](https://github.com/CarlosCortizasCT)! - Internal refactor to migrate spacing design tokens naming.

- Updated dependencies [[`70dcbf909`](https://github.com/commercetools/ui-kit/commit/70dcbf9093a96251149f960f68d67dfee28aaea0), [`9340db5e2`](https://github.com/commercetools/ui-kit/commit/9340db5e268fd83d478c1419361b1719800fd4cd), [`ecd88cf12`](https://github.com/commercetools/ui-kit/commit/ecd88cf12d8d4d5324c9a0cb8f126ba130b9652a), [`f33e1107a`](https://github.com/commercetools/ui-kit/commit/f33e1107a0e0cb3eb12fbcfeec848db00e1334b4), [`456712a7c`](https://github.com/commercetools/ui-kit/commit/456712a7cb697fde97422a2ebedaefa81f69f948)]:
  - @commercetools-uikit/design-system@15.6.0
  - @commercetools-uikit/accessible-button@15.6.0
  - @commercetools-uikit/utils@15.6.0

## 15.5.1

### Patch Changes

- Updated dependencies [[`5ad5f2f6e`](https://github.com/commercetools/ui-kit/commit/5ad5f2f6ec2ff17b7663823cb14c98cb5221c567)]:
  - @commercetools-uikit/design-system@15.5.1
  - @commercetools-uikit/accessible-button@15.5.1
  - @commercetools-uikit/utils@15.5.1

## 15.5.0

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@15.5.0
  - @commercetools-uikit/accessible-button@15.5.0
  - @commercetools-uikit/utils@15.5.0

## 15.4.0

### Patch Changes

- [#2298](https://github.com/commercetools/ui-kit/pull/2298) [`fa4a08876`](https://github.com/commercetools/ui-kit/commit/fa4a08876b44060ef5e0d517946c9c8e47e666f5) Thanks [@renovate](https://github.com/apps/renovate)! - Update jest typescript definitions dependency

- Updated dependencies [[`3aeff799e`](https://github.com/commercetools/ui-kit/commit/3aeff799e9abcf3b7e4ffde42b14edabffec0cbf), [`fa4a08876`](https://github.com/commercetools/ui-kit/commit/fa4a08876b44060ef5e0d517946c9c8e47e666f5), [`662dd50b5`](https://github.com/commercetools/ui-kit/commit/662dd50b55f7927d9872799ea0fce85c3fa06d15), [`662dd50b5`](https://github.com/commercetools/ui-kit/commit/662dd50b55f7927d9872799ea0fce85c3fa06d15), [`98b44f160`](https://github.com/commercetools/ui-kit/commit/98b44f160176f208fd74347667eaa4ee3ec3e985), [`7371c4aea`](https://github.com/commercetools/ui-kit/commit/7371c4aeabaefbe79ae5eb24e0030da7fac63924), [`20fb4adf6`](https://github.com/commercetools/ui-kit/commit/20fb4adf6ee8d3cd6007362ffcba15f2594510f7), [`574389e46`](https://github.com/commercetools/ui-kit/commit/574389e46b20267a0779cdedd44d360cd30483a6), [`573671542`](https://github.com/commercetools/ui-kit/commit/573671542d87c5ff67c34ed00773c5636691f2d7), [`81cf09def`](https://github.com/commercetools/ui-kit/commit/81cf09def6f792df0b2d24d8a0ee0075ffb75c75)]:
  - @commercetools-uikit/design-system@15.4.0
  - @commercetools-uikit/accessible-button@15.4.0
  - @commercetools-uikit/utils@15.4.0

## 15.3.0

### Minor Changes

- [#2227](https://github.com/commercetools/ui-kit/pull/2227) [`ab2f6e14d`](https://github.com/commercetools/ui-kit/commit/ab2f6e14d492db3f9d0985831b402e61d69684da) Thanks [@kark](https://github.com/kark)! - Prepare theming support in our design system.

  This is an internal change to restructure how we define and use design tokens, in particular by relying on CSS variables. Consumers are not affected by any of these changes.

  Note that the `customProperties` object exported from the `@commercetools-uikit/design-system` package is now deprecated (although still exported for backwards compatibility) in favour of the `designTokens` object.

### Patch Changes

- Updated dependencies [[`ab2f6e14d`](https://github.com/commercetools/ui-kit/commit/ab2f6e14d492db3f9d0985831b402e61d69684da)]:
  - @commercetools-uikit/design-system@15.3.0
  - @commercetools-uikit/accessible-button@15.3.0
  - @commercetools-uikit/utils@15.3.0

## 15.2.4

### Patch Changes

- [#2293](https://github.com/commercetools/ui-kit/pull/2293) [`61794582e`](https://github.com/commercetools/ui-kit/commit/61794582e58b068e3cce3dda371be51938c133dc) Thanks [@Rhotimee](https://github.com/Rhotimee)! - Fix ViewSwitcher background color

- Updated dependencies []:
  - @commercetools-uikit/design-system@15.2.4
  - @commercetools-uikit/accessible-button@15.2.4
  - @commercetools-uikit/utils@15.2.4

## 15.2.3

### Patch Changes

- [#2285](https://github.com/commercetools/ui-kit/pull/2285) [`ee4d75201`](https://github.com/commercetools/ui-kit/commit/ee4d7520190dcfd939ea5a979a3bd8cc92c20c94) Thanks [@emmenko](https://github.com/emmenko)! - Update some dependencies

- Updated dependencies [[`ee4d75201`](https://github.com/commercetools/ui-kit/commit/ee4d7520190dcfd939ea5a979a3bd8cc92c20c94)]:
  - @commercetools-uikit/design-system@15.2.3
  - @commercetools-uikit/accessible-button@15.2.3
  - @commercetools-uikit/utils@15.2.3

## 15.2.2

### Patch Changes

- Updated dependencies [[`f467406e1`](https://github.com/commercetools/ui-kit/commit/f467406e13d30a6fe983a1e493df5bf5dfd23105)]:
  - @commercetools-uikit/accessible-button@15.2.2
  - @commercetools-uikit/design-system@15.2.2
  - @commercetools-uikit/utils@15.2.2

## 15.2.1

### Patch Changes

- Updated dependencies [[`83e33a84c`](https://github.com/commercetools/ui-kit/commit/83e33a84c861ef3cab2eca4333f11cd414546c2b)]:
  - @commercetools-uikit/utils@15.2.1
  - @commercetools-uikit/accessible-button@15.2.1
  - @commercetools-uikit/design-system@15.2.1

## 15.2.0

### Minor Changes

- [#2240](https://github.com/commercetools/ui-kit/pull/2240) [`9c2c553e6`](https://github.com/commercetools/ui-kit/commit/9c2c553e6db90f0d44af7f4c631c5aaf0c70e8c7) Thanks [@tdeekens](https://github.com/tdeekens)! - Add support for using the `<ViewSwitcher>` component in a controlled mode.

  To make the component controlled you need to pass a prop `selectedValue` and `onChange` to the `<ViewSwitcher.Group>` component.

  When the component is controlled, the parent must handle the state updates. This can be useful when the state is maintained for example in the URL.

  See example usage:

  ```jsx
  const ControlledExample = () => {
    const [seletedValue, setSelectedValue] = useState('button 1');

    return (
      <ViewSwitcher.Group
        selectedValue={seletedValue}
        onChange={setSelectedValue}
      >
        >
        <ViewSwitcher.Button isDisabled value="button 1">
          View 1
        </ViewSwitcher.Button>
        <ViewSwitcher.Button value="button 2">View 2</ViewSwitcher.Button>
        <ViewSwitcher.Button value="button 3">View 3</ViewSwitcher.Button>
      </ViewSwitcher.Group>
    );
  };
  ```

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@15.2.0
  - @commercetools-uikit/accessible-button@15.2.0
  - @commercetools-uikit/utils@15.2.0

## 15.1.2

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@15.1.2
  - @commercetools-uikit/accessible-button@15.1.2
  - @commercetools-uikit/utils@15.1.2

## 15.1.1

### Patch Changes

- Updated dependencies []:
  - @commercetools-uikit/design-system@15.1.1
  - @commercetools-uikit/accessible-button@15.1.1
  - @commercetools-uikit/utils@15.1.1

## 15.1.0

### Minor Changes

- [#2198](https://github.com/commercetools/ui-kit/pull/2198) [`f2f96416b`](https://github.com/commercetools/ui-kit/commit/f2f96416be37ae8aeb9fa49e40e58c0bd7cac837) Thanks [@Rhotimee](https://github.com/Rhotimee)! - Add ViewSwitcher to ui-kit.

  ViewSwitchers allow users to toggle between two or more different views of the same, similar or related content items within the same space on screen.

### Patch Changes

- Updated dependencies [[`6cdd80024`](https://github.com/commercetools/ui-kit/commit/6cdd80024436755b68544992af1f8361cc7ff52a)]:
  - @commercetools-uikit/utils@15.1.0
  - @commercetools-uikit/accessible-button@15.1.0
  - @commercetools-uikit/design-system@15.1.0
