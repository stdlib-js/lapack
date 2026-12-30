# CHANGELOG

> Package changelog.

<section class="release" id="unreleased">

## Unreleased (2026-12-30)

<section class="features">

### Features

-   [`c3c4692`](https://github.com/stdlib-js/stdlib/commit/c3c46923b50c668ecde52feee752ca76cc995d02) - update `lapack/base` TypeScript declarations [(#13872)](https://github.com/stdlib-js/stdlib/pull/13872)
-   [`cabd812`](https://github.com/stdlib-js/stdlib/commit/cabd81268d4b6b29d3fbe026c61772b8b9f53367) - add `dlaruv` to namespace
-   [`3a169fa`](https://github.com/stdlib-js/stdlib/commit/3a169fa527bb9ea60481a5b343ce1b0f0ecae87c) - add `lapack/base/dlaruv` [(#12443)](https://github.com/stdlib-js/stdlib/pull/12443)
-   [`367d0a4`](https://github.com/stdlib-js/stdlib/commit/367d0a4d6f44639b819cbe30b0f39b7c54ff29ed) - update `lapack/base` TypeScript declarations [(#13042)](https://github.com/stdlib-js/stdlib/pull/13042)
-   [`1d06a97`](https://github.com/stdlib-js/stdlib/commit/1d06a97f98ef9a833194d382e1a37dfea0aeb01c) - add `disnan` and `dlaisnan` to namespace
-   [`d7e242d`](https://github.com/stdlib-js/stdlib/commit/d7e242d798685e1e1f8e01685df2f98419aa67f2) - add `dlarf` to namespace
-   [`7588097`](https://github.com/stdlib-js/stdlib/commit/758809791cec0d8392bf22d7956d811d6af9e663) - add `lapack/base/dlarf` [(#12331)](https://github.com/stdlib-js/stdlib/pull/12331)
-   [`bcf3247`](https://github.com/stdlib-js/stdlib/commit/bcf324780e652c398ffe119260cd3431513c858d) - add `lapack/base/disnan` [(#12289)](https://github.com/stdlib-js/stdlib/pull/12289)

</section>

<!-- /.features -->

<section class="bug-fixes">

### Bug Fixes

-   [`f375f39`](https://github.com/stdlib-js/stdlib/commit/f375f3915df52f7fdf023c2a25d33d93deffbcf6) - return output matrix unchanged when M or N is nonpositive [(#18039)](https://github.com/stdlib-js/stdlib/pull/18039)
-   [`fa17ce3`](https://github.com/stdlib-js/stdlib/commit/fa17ce33010f7158363becd02e0545c35a548e97) - address off-by-one indexing bug [(#13436)](https://github.com/stdlib-js/stdlib/pull/13436)

</section>

<!-- /.bug-fixes -->

<section class="breaking-changes">

### BREAKING CHANGES

-   [`3881298`](https://github.com/stdlib-js/stdlib/commit/388129848c187db1174c5a23006f56ec09ccfea7): use separate output arrays

    -   This commit replaces a single output array with two separate output array arguments, thus more closely mirroring the underlying LAPACK API. This further allows for eventually providing separate ndarray arguments for the respective quantities, which is a general pattern we are working toward.

</section>

<!-- /.breaking-changes -->

<section class="issues">

### Closed Issues

This release closes the following issue:

[#14920](https://github.com/stdlib-js/stdlib/issues/14920)

</section>

<!-- /.issues -->

<section class="commits">

### Commits

<details>

-   [`f375f39`](https://github.com/stdlib-js/stdlib/commit/f375f3915df52f7fdf023c2a25d33d93deffbcf6) - **fix:** return output matrix unchanged when M or N is nonpositive [(#18039)](https://github.com/stdlib-js/stdlib/pull/18039) _(by Aryan Sharma)_
-   [`f3c58da`](https://github.com/stdlib-js/stdlib/commit/f3c58dac2e169f31ec9c66c28621bb972fd42805) - **docs:** fix incorrect outputs and broken examples [(#17827)](https://github.com/stdlib-js/stdlib/pull/17827) _(by Abhay Siri A M)_
-   [`31fd4ed`](https://github.com/stdlib-js/stdlib/commit/31fd4ed6978e4fe78b2d3383899b3da218113148) - **bench:** ensure all matrix elements are initialized [(#17822)](https://github.com/stdlib-js/stdlib/pull/17822) _(by Aryan Sharma)_
-   [`5c704cb`](https://github.com/stdlib-js/stdlib/commit/5c704cbcb07a3a9bdb67520d7e1bad580e5f3d0d) - **docs:** update Markdown equation elements _(by stdlib-bot)_
-   [`3881298`](https://github.com/stdlib-js/stdlib/commit/388129848c187db1174c5a23006f56ec09ccfea7) - **refactor:** update `lapack/base/dlassq` to use separate output arrays [(#15668)](https://github.com/stdlib-js/stdlib/pull/15668) _(by Ujjwal Verma, Athan Reines)_
-   [`78ad2fa`](https://github.com/stdlib-js/stdlib/commit/78ad2fa5dbb12ce808dec93197d5343745ff91b8) - **docs:** normalize trailing newlines in REPL help texts [(#16420)](https://github.com/stdlib-js/stdlib/pull/16420) _(by Philipp Burckhardt)_
-   [`4e877c8`](https://github.com/stdlib-js/stdlib/commit/4e877c85411aa77d0c12104a569f81a87b82673b) - **docs:** update type [(#16330)](https://github.com/stdlib-js/stdlib/pull/16330) _(by Philipp Burckhardt)_
-   [`7bf6853`](https://github.com/stdlib-js/stdlib/commit/7bf68530dd12fe22f2ec82d68e1f9a591ab042c0) - **chore:** clean-up [(#16303)](https://github.com/stdlib-js/stdlib/pull/16303) _(by Philipp Burckhardt)_
-   [`28a3ebe`](https://github.com/stdlib-js/stdlib/commit/28a3ebeb8860701c68a7e9fe0416daabb7046a1b) - **docs:** update parameter types [(#16220)](https://github.com/stdlib-js/stdlib/pull/16220) _(by Philipp Burckhardt)_
-   [`e78f04d`](https://github.com/stdlib-js/stdlib/commit/e78f04d723599f35af5b3c1bed2454d89a26d44d) - **test:** migrate `blas/base/wasm/cscal` to ULP-based assertions [(#15188)](https://github.com/stdlib-js/stdlib/pull/15188) _(by Athan Reines, Philipp Burckhardt)_
-   [`b9886c4`](https://github.com/stdlib-js/stdlib/commit/b9886c4636fe60661e2c37ceaf70de728430d388) - **test:** migrate `lapack/base/spttrf` to ULP-based assertions [(#15240)](https://github.com/stdlib-js/stdlib/pull/15240) _(by Athan Reines, Philipp Burckhardt)_
-   [`b7e60b2`](https://github.com/stdlib-js/stdlib/commit/b7e60b2b7f998298a72f1448681a2180a2b8c7f4) - **test:** migrate `lapack/base/dpttrf` to ULP-based assertions [(#15358)](https://github.com/stdlib-js/stdlib/pull/15358) _(by Athan Reines, Philipp Burckhardt)_
-   [`1e05f05`](https://github.com/stdlib-js/stdlib/commit/1e05f05fc4151d680febc6ae20bd8cdc73d85568) - **chore:** fix JavaScript lint errors [(#14999)](https://github.com/stdlib-js/stdlib/pull/14999) _(by Kanika Sharma)_
-   [`96b9b4e`](https://github.com/stdlib-js/stdlib/commit/96b9b4e6b3cfd7a9744e51fa5504a1eb77dc0b25) - **test:** migrate `lapack/base/dladiv` to ULP-based assertions [(#15086)](https://github.com/stdlib-js/stdlib/pull/15086) _(by Philipp Burckhardt)_
-   [`48d429b`](https://github.com/stdlib-js/stdlib/commit/48d429bf624b23e053d26a3050ebcd20c79f7a25) - **test:** migrate `lapack/base/dlapy2` to ULP-based assertions [(#14958)](https://github.com/stdlib-js/stdlib/pull/14958) _(by Philipp Burckhardt, Athan Reines)_
-   [`607bbc6`](https://github.com/stdlib-js/stdlib/commit/607bbc6e104c273e5b26cabfb21a8c06f3d5d375) - **build:** avoid false positives in ESLint rule `jsdoc-doctest-decimal-point` [(#14644)](https://github.com/stdlib-js/stdlib/pull/14644) _(by Philipp Burckhardt, Athan Reines)_
-   [`3208321`](https://github.com/stdlib-js/stdlib/commit/320832192c8d32b18d24c7342ba1cf03cc5affea) - **bench:** refactor to use dynamic memory allocation [(#14099)](https://github.com/stdlib-js/stdlib/pull/14099) _(by Philipp Burckhardt, Athan Reines)_
-   [`c3c4692`](https://github.com/stdlib-js/stdlib/commit/c3c46923b50c668ecde52feee752ca76cc995d02) - **feat:** update `lapack/base` TypeScript declarations [(#13872)](https://github.com/stdlib-js/stdlib/pull/13872) _(by stdlib-bot)_
-   [`67eddb8`](https://github.com/stdlib-js/stdlib/commit/67eddb82a1bae564f3603d48d158c820717bf45d) - **docs:** update namespace table of contents [(#13873)](https://github.com/stdlib-js/stdlib/pull/13873) _(by stdlib-bot)_
-   [`cabd812`](https://github.com/stdlib-js/stdlib/commit/cabd81268d4b6b29d3fbe026c61772b8b9f53367) - **feat:** add `dlaruv` to namespace _(by Athan Reines)_
-   [`156aaa1`](https://github.com/stdlib-js/stdlib/commit/156aaa1c98135aae4cfcb5161d5d1fcec0dd8c6a) - **bench:** update benchmarks to use decimal literals [(#13859)](https://github.com/stdlib-js/stdlib/pull/13859) _(by Philipp Burckhardt)_
-   [`3a169fa`](https://github.com/stdlib-js/stdlib/commit/3a169fa527bb9ea60481a5b343ce1b0f0ecae87c) - **feat:** add `lapack/base/dlaruv` [(#12443)](https://github.com/stdlib-js/stdlib/pull/12443) _(by Pratik, Athan Reines, Karan Anand)_
-   [`4a0c3be`](https://github.com/stdlib-js/stdlib/commit/4a0c3be4719f713b69a8ff6b66cc3b0573bf4444) - **docs:** update Markdown equation elements _(by stdlib-bot)_
-   [`f748b45`](https://github.com/stdlib-js/stdlib/commit/f748b45d1e3b17e3ccbd096268bf186fdeaee5ab) - **docs:** update Markdown equation SVGs _(by stdlib-bot)_
-   [`b953edd`](https://github.com/stdlib-js/stdlib/commit/b953edd95d0ca1b521d0abbd2c2719d099ff7807) - **refactor:** use `constants/float64/nan` and clean-up [(#13585)](https://github.com/stdlib-js/stdlib/pull/13585) _(by Philipp Burckhardt)_
-   [`cdfae66`](https://github.com/stdlib-js/stdlib/commit/cdfae66a9ae0928872945a2f12cbfd185ea76fe4) - **chore:** clean-up [(#13487)](https://github.com/stdlib-js/stdlib/pull/13487) _(by Philipp Burckhardt)_
-   [`199bb30`](https://github.com/stdlib-js/stdlib/commit/199bb30fd65e5ae83acd090f856fd0401edb8acb) - **docs:** update descriptions [(#13481)](https://github.com/stdlib-js/stdlib/pull/13481) _(by Philipp Burckhardt)_
-   [`fa17ce3`](https://github.com/stdlib-js/stdlib/commit/fa17ce33010f7158363becd02e0545c35a548e97) - **fix:** address off-by-one indexing bug [(#13436)](https://github.com/stdlib-js/stdlib/pull/13436) _(by Aayush Khanna, Athan Reines)_
-   [`2ad0b70`](https://github.com/stdlib-js/stdlib/commit/2ad0b70d4eae5bbc62b70d5010ce457e748670c4) - **docs:** document empty-matrix return value [(#13396)](https://github.com/stdlib-js/stdlib/pull/13396) _(by Philipp Burckhardt)_
-   [`8fc9974`](https://github.com/stdlib-js/stdlib/commit/8fc99743f66763d218b180d7e4c98a3e889ae05a) - **docs:** add missing trailing periods to package descriptions [(#13086)](https://github.com/stdlib-js/stdlib/pull/13086) _(by Karan Anand)_
-   [`6a301dd`](https://github.com/stdlib-js/stdlib/commit/6a301ddefd0cf3bd4c05b26ff69aaaebaa356b83) - **docs:** update namespace table of contents [(#13043)](https://github.com/stdlib-js/stdlib/pull/13043) _(by stdlib-bot)_
-   [`367d0a4`](https://github.com/stdlib-js/stdlib/commit/367d0a4d6f44639b819cbe30b0f39b7c54ff29ed) - **feat:** update `lapack/base` TypeScript declarations [(#13042)](https://github.com/stdlib-js/stdlib/pull/13042) _(by stdlib-bot)_
-   [`1d06a97`](https://github.com/stdlib-js/stdlib/commit/1d06a97f98ef9a833194d382e1a37dfea0aeb01c) - **feat:** add `disnan` and `dlaisnan` to namespace _(by Athan Reines)_
-   [`d7e242d`](https://github.com/stdlib-js/stdlib/commit/d7e242d798685e1e1f8e01685df2f98419aa67f2) - **feat:** add `dlarf` to namespace _(by Athan Reines)_
-   [`7588097`](https://github.com/stdlib-js/stdlib/commit/758809791cec0d8392bf22d7956d811d6af9e663) - **feat:** add `lapack/base/dlarf` [(#12331)](https://github.com/stdlib-js/stdlib/pull/12331) _(by Pratik, Athan Reines, Karan Anand, Athan Reines)_
-   [`0c1e34d`](https://github.com/stdlib-js/stdlib/commit/0c1e34d0a376db33740aed4f1144af35da039bca) - **bench:** fix name _(by Athan Reines)_
-   [`89ad25d`](https://github.com/stdlib-js/stdlib/commit/89ad25dc6893c7496faf3e32b92518d78072c8e3) - **chore:** fix descriptions _(by Athan Reines)_
-   [`bcf3247`](https://github.com/stdlib-js/stdlib/commit/bcf324780e652c398ffe119260cd3431513c858d) - **feat:** add `lapack/base/disnan` [(#12289)](https://github.com/stdlib-js/stdlib/pull/12289) _(by Pratik, Athan Reines, Karan Anand)_
-   [`fe0c3ea`](https://github.com/stdlib-js/stdlib/commit/fe0c3ea063fe8c5c4f8b0c299f5b49e45e00df55) - **docs:** update `lapack/base` TypeScript declarations [(#12687)](https://github.com/stdlib-js/stdlib/pull/12687) _(by stdlib-bot)_
-   [`1625581`](https://github.com/stdlib-js/stdlib/commit/162558107026b743bb22b09701ab62f601e7058f) - **docs:** fix examples in `lapack/base` [(#12671)](https://github.com/stdlib-js/stdlib/pull/12671) _(by Philipp Burckhardt)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 9 people contributed to this release. Thank you to the following contributors:

-   Aayush Khanna
-   Abhay Siri A M
-   Aryan Sharma
-   Athan Reines
-   Kanika Sharma
-   Karan Anand
-   Philipp Burckhardt
-   Pratik
-   Ujjwal Verma

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.2.1">

## 0.2.1 (2026-06-05)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.2.0">

## 0.2.0 (2026-06-05)

<section class="features">

### Features

-   [`b4f3a9c`](https://github.com/stdlib-js/stdlib/commit/b4f3a9ce4f360b38a6d4d8112fdb9b86cdac0073) - add `lapack/base/dlaisnan` [(#12183)](https://github.com/stdlib-js/stdlib/pull/12183)
-   [`59f6e29`](https://github.com/stdlib-js/stdlib/commit/59f6e29cdc1cbde16ae592fa5c168992d08edbcc) - update `lapack/base` TypeScript declarations
-   [`18b2372`](https://github.com/stdlib-js/stdlib/commit/18b2372476178bcaa6bd7ddc69396f0e87dc93f2) - add missing exports to namespaces
-   [`126ff36`](https://github.com/stdlib-js/stdlib/commit/126ff36b5fd11cbf87771a6a82cd942412cec0cb) - add `lapack/base/dlarf1f` [(#7540)](https://github.com/stdlib-js/stdlib/pull/7540)
-   [`adef3c5`](https://github.com/stdlib-js/stdlib/commit/adef3c5d87679c2b0b50fb8bee3bb91abc1be64a) - add `lapack/base/dladiv` [(#7916)](https://github.com/stdlib-js/stdlib/pull/7916)
-   [`fb9d401`](https://github.com/stdlib-js/stdlib/commit/fb9d4016b7ae28a2f2a68188eace05bbb9be44ff) - add missing functions to namespace
-   [`59f3ca9`](https://github.com/stdlib-js/stdlib/commit/59f3ca930abd58ce6d8ce9d74f0389b7d7f0e847) - add C implementation
-   [`b798293`](https://github.com/stdlib-js/stdlib/commit/b798293de89c22ced40a44a8bd751736ab2035c5) - add initial `lapack/base/xerbla`
-   [`9f5cf9c`](https://github.com/stdlib-js/stdlib/commit/9f5cf9c9fa0c7f9d9c967d510d89c15781c66b34) - add error codes
-   [`25ef497`](https://github.com/stdlib-js/stdlib/commit/25ef49759c944e033f329795fe9ada2a5e296e5b) - add `lapack/base/shared`
-   [`01d9619`](https://github.com/stdlib-js/stdlib/commit/01d9619612325b9d7a3429a4aa714929762e7beb) - add `lapack/base/dlaset` [(#7467)](https://github.com/stdlib-js/stdlib/pull/7467)
-   [`86ac66b`](https://github.com/stdlib-js/stdlib/commit/86ac66b74c8df1c04407cb4160051621e8ce3da8) - add `lapack/base/iladlc` [(#7083)](https://github.com/stdlib-js/stdlib/pull/7083)
-   [`f3c3d72`](https://github.com/stdlib-js/stdlib/commit/f3c3d72625ae483437a06f9e5f2da38354aa7ef1) - add `lapack/base/iladlr` [(#7076)](https://github.com/stdlib-js/stdlib/pull/7076)
-   [`fa8250e`](https://github.com/stdlib-js/stdlib/commit/fa8250e71f95a3a9c5be81affa3d7bd634370cd5) - add `lapack/base/dlapy3` [(#7144)](https://github.com/stdlib-js/stdlib/pull/7144)
-   [`962d072`](https://github.com/stdlib-js/stdlib/commit/962d0727294945bd6570dbe2d7e39625f9469d3a) - add `lapack/base/dlapy2` [(#7120)](https://github.com/stdlib-js/stdlib/pull/7120)
-   [`54b8104`](https://github.com/stdlib-js/stdlib/commit/54b810456e845ffc01712d66cc773a1613884767) - add `lapack/base/dgttrf` [(#5754)](https://github.com/stdlib-js/stdlib/pull/5754)
-   [`41f4b7a`](https://github.com/stdlib-js/stdlib/commit/41f4b7adff17197d04cc261c774bfb6601cc6e2c) - add `lapack/base/claswp` [(#5525)](https://github.com/stdlib-js/stdlib/pull/5525)
-   [`e7f973d`](https://github.com/stdlib-js/stdlib/commit/e7f973d92279cc05d82c9d330fc2398a80971253) - add `lapack/base/zlaswp` [(#5496)](https://github.com/stdlib-js/stdlib/pull/5496)
-   [`8e8437c`](https://github.com/stdlib-js/stdlib/commit/8e8437c92781ac1873dc5df96daae1ef17a2ce1f) - update namespace TypeScript declarations [(#4843)](https://github.com/stdlib-js/stdlib/pull/4843)
-   [`5672a23`](https://github.com/stdlib-js/stdlib/commit/5672a237940993661dadb9023f27f08e93683ad0) - add `crot` to namespace
-   [`19972bb`](https://github.com/stdlib-js/stdlib/commit/19972bbd6ddf6bf8b7fbc8f61c9da84e73483da6) - add `lapack/base/crot`
-   [`a242756`](https://github.com/stdlib-js/stdlib/commit/a2427567611f02b499c66554c1c9e8a8f8a544f5) - add `claset` to namespace
-   [`c1fef06`](https://github.com/stdlib-js/stdlib/commit/c1fef0653287db93debf75a4475ef93b62c16b8c) - add `lapack/base/claset`
-   [`5b6f583`](https://github.com/stdlib-js/stdlib/commit/5b6f583e159597ae59fd1c5e4e9efa598748f8d1) - add `clacgv` to namespace
-   [`0599ed1`](https://github.com/stdlib-js/stdlib/commit/0599ed151008140acb46e6a100de0bb77b1245fe) - add `lapack/base/clacgv`
-   [`7c68b0f`](https://github.com/stdlib-js/stdlib/commit/7c68b0fbbde33f65af2d235f664bf338887cfd39) - add `zrot` to namespace
-   [`67683bb`](https://github.com/stdlib-js/stdlib/commit/67683bbcbd33517be6b1d8a750ad55c9b198c32b) - add `zlaset` to namespace
-   [`a882f1a`](https://github.com/stdlib-js/stdlib/commit/a882f1a1bb423c18084cfe2fc8d0a434611cd859) - add `zlacpy` to namespace
-   [`80ea14a`](https://github.com/stdlib-js/stdlib/commit/80ea14ae09c92bb326136f001d4890853734e48d) - add `zlacgv` to namespace
-   [`9d0a679`](https://github.com/stdlib-js/stdlib/commit/9d0a6798f51283afb4b99f61cd37c9f1e68b0d24) - add `slaswp` to namespace
-   [`46b8aef`](https://github.com/stdlib-js/stdlib/commit/46b8aefeb4a07b47bb9e97f339aafb4ebce06cb6) - add `sgetrans` to namespace
-   [`45eaf02`](https://github.com/stdlib-js/stdlib/commit/45eaf02b738da38753ecd7c45ed29129f6ae149b) - add `dlamch` to namespace
-   [`847f30e`](https://github.com/stdlib-js/stdlib/commit/847f30ea0c4d5429f65f246df28f810132549a3e) - add `dgetrans` to namespace
-   [`83dfeb3`](https://github.com/stdlib-js/stdlib/commit/83dfeb39a53c5a78f7487527cdbe80222bff9b26) - add `clacpy` to namespace
-   [`769cda1`](https://github.com/stdlib-js/stdlib/commit/769cda16d60b1f56bc6289d889fede8934dd75db) - add `lapack/base/clacpy`
-   [`8995729`](https://github.com/stdlib-js/stdlib/commit/8995729d86baba1711ca5c1305ebca1bb990f3ff) - add `lapack/base/zlaset` [(#4789)](https://github.com/stdlib-js/stdlib/pull/4789)
-   [`4e3292d`](https://github.com/stdlib-js/stdlib/commit/4e3292d5f4d82776caafbe046d8ee4a423faee4f) - add `lapack/base/zlacgv` [(#4725)](https://github.com/stdlib-js/stdlib/pull/4725)
-   [`86163ea`](https://github.com/stdlib-js/stdlib/commit/86163ea9143a5f40e58f1d5c7307eaa07a64a39c) - add `lapack/base/zrot` [(#4772)](https://github.com/stdlib-js/stdlib/pull/4772)
-   [`5e9a3e9`](https://github.com/stdlib-js/stdlib/commit/5e9a3e996d3494379ad6396856ee3a1fd0c06a61) - add `lapack/base/zlacpy` [(#4703)](https://github.com/stdlib-js/stdlib/pull/4703)
-   [`8b1548f`](https://github.com/stdlib-js/stdlib/commit/8b1548fb45c1ff131f5edac20cb984344a2d28ec) - update namespace TypeScript declarations [(#3190)](https://github.com/stdlib-js/stdlib/pull/3190)

</section>

<!-- /.features -->

<section class="bug-fixes">

### Bug Fixes

-   [`5b1c0fd`](https://github.com/stdlib-js/stdlib/commit/5b1c0fd3f21b52b9cf1a791ab74367a08e79b2c8) - add missing exports comments
-   [`933ae5e`](https://github.com/stdlib-js/stdlib/commit/933ae5eaa70b01019a3b8880d2666dddbd129298) - remove xerbla from namespaces
-   [`f51b061`](https://github.com/stdlib-js/stdlib/commit/f51b061fd0ed716d4c7ea79a49b838234dc55bef) - rename symbol to avoid conflict

</section>

<!-- /.bug-fixes -->

<section class="breaking-changes">

### BREAKING CHANGES

-   [`8e8437c`](https://github.com/stdlib-js/stdlib/commit/8e8437c92781ac1873dc5df96daae1ef17a2ce1f): remove `stats/base/dcumaxabs`

    -   To migrate, users should access `dcumaxabs` via the `stats/strided` namespace.

-   [`8b1548f`](https://github.com/stdlib-js/stdlib/commit/8b1548fb45c1ff131f5edac20cb984344a2d28ec): update namespace declarations

    -   To migrate, users should consult the corresponding packages containing the respective implementations to determine what is breaking. The primary breakages come from the `blas/*` namespace, where we recently refactored how top-level BLAS APIs operate on input arguments.

</section>

<!-- /.breaking-changes -->

<section class="issues">

### Closed Issues

A total of 8 issues were closed in this release:

[#5052](https://github.com/stdlib-js/stdlib/issues/5052), [#6270](https://github.com/stdlib-js/stdlib/issues/6270), [#7335](https://github.com/stdlib-js/stdlib/issues/7335), [#9128](https://github.com/stdlib-js/stdlib/issues/9128), [#9149](https://github.com/stdlib-js/stdlib/issues/9149), [#9150](https://github.com/stdlib-js/stdlib/issues/9150), [#9527](https://github.com/stdlib-js/stdlib/issues/9527), [#9687](https://github.com/stdlib-js/stdlib/issues/9687)

</section>

<!-- /.issues -->

<section class="commits">

### Commits

<details>

-   [`b4f3a9c`](https://github.com/stdlib-js/stdlib/commit/b4f3a9ce4f360b38a6d4d8112fdb9b86cdac0073) - **feat:** add `lapack/base/dlaisnan` [(#12183)](https://github.com/stdlib-js/stdlib/pull/12183) _(by Pratik, Karan Anand)_
-   [`b9dbd3e`](https://github.com/stdlib-js/stdlib/commit/b9dbd3e3105c2449bb1f6b95f8c442bbb5b14552) - **chore:** remove misspelled keyword [(#12368)](https://github.com/stdlib-js/stdlib/pull/12368) _(by Philipp Burckhardt)_
-   [`212d36e`](https://github.com/stdlib-js/stdlib/commit/212d36e260c813c5969e4b3c26f4b04766fd6df8) - **docs:** improve doctests for complex number typed arrays in `lapack/base/zrot` [(#12025)](https://github.com/stdlib-js/stdlib/pull/12025) _(by Karan Anand)_
-   [`88fbe64`](https://github.com/stdlib-js/stdlib/commit/88fbe641ebaee224f8ab9b4bf9bb18a1634222fb) - **docs:** improve doctests for complex number typed arrays in `lapack/base/zlaset` [(#12024)](https://github.com/stdlib-js/stdlib/pull/12024) _(by Karan Anand)_
-   [`1c9bfd0`](https://github.com/stdlib-js/stdlib/commit/1c9bfd028c7654e21291e3f4a88fcf3918628532) - **docs:** improve doctests for complex number typed arrays in `lapack/base/clacgv` [(#12018)](https://github.com/stdlib-js/stdlib/pull/12018) _(by Karan Anand)_
-   [`7ede528`](https://github.com/stdlib-js/stdlib/commit/7ede5282c0a043ac93f65d48e28c494a68f05182) - **docs:** improve doctests for complex number typed arrays in `lapack/base/clacpy` [(#12019)](https://github.com/stdlib-js/stdlib/pull/12019) _(by Karan Anand)_
-   [`68d17f7`](https://github.com/stdlib-js/stdlib/commit/68d17f71701c225b1b06a31608744834ad9d4d1b) - **docs:** improve doctests for complex number typed arrays in `lapack/base/claset` [(#12020)](https://github.com/stdlib-js/stdlib/pull/12020) _(by Karan Anand)_
-   [`f578bc5`](https://github.com/stdlib-js/stdlib/commit/f578bc5f6f1694fe79556b5dca8952475ba4e1d5) - **docs:** improve doctests for complex number typed arrays in `lapack/base/crot` [(#12021)](https://github.com/stdlib-js/stdlib/pull/12021) _(by Karan Anand)_
-   [`e65ccd3`](https://github.com/stdlib-js/stdlib/commit/e65ccd36d3a8de184de6c571c713460a55094c18) - **docs:** improve doctests for complex number typed arrays in `lapack/base/zlacgv` [(#12022)](https://github.com/stdlib-js/stdlib/pull/12022) _(by Karan Anand)_
-   [`c3ec7e6`](https://github.com/stdlib-js/stdlib/commit/c3ec7e609d14e5144404f1317b892761e6287217) - **docs:** improve doctests for complex number typed arrays in `lapack/base/zlacpy` [(#12023)](https://github.com/stdlib-js/stdlib/pull/12023) _(by Karan Anand)_
-   [`be81190`](https://github.com/stdlib-js/stdlib/commit/be811905823892d811c91784aec3f511ae6be5d3) - **docs:** improve doctests for complex number typed arrays in `lapack/base` [(#12026)](https://github.com/stdlib-js/stdlib/pull/12026) _(by Karan Anand)_
-   [`01ddffb`](https://github.com/stdlib-js/stdlib/commit/01ddffb2a994e58185114b2c17725c86f35c6a64) - **docs:** propagate recent fixes across `stats/base/dists` and `lapack/base` [(#11999)](https://github.com/stdlib-js/stdlib/pull/11999) _(by Philipp Burckhardt, Athan Reines)_
-   [`45da043`](https://github.com/stdlib-js/stdlib/commit/45da04383459fdf55aaf55f9a8dc8ce19c6839c4) - **bench:** refactor to use string interpolation in `lapack` [(#11610)](https://github.com/stdlib-js/stdlib/pull/11610) _(by Karan Anand)_
-   [`0b4edd7`](https://github.com/stdlib-js/stdlib/commit/0b4edd7b897b98d935ef9ece66115ea7f42aec52) - **style:** fix require statements [(#11478)](https://github.com/stdlib-js/stdlib/pull/11478) _(by stdlib-bot)_
-   [`09675ac`](https://github.com/stdlib-js/stdlib/commit/09675ac400d407006844e7463fbdb4efad6ba227) - **docs:** update examples _(by Athan Reines)_
-   [`3172206`](https://github.com/stdlib-js/stdlib/commit/317220684f42b0b7c51373e65eb354e7d2be6fc7) - **bench:** fix description _(by Athan Reines)_
-   [`33e892a`](https://github.com/stdlib-js/stdlib/commit/33e892a03f8c628919751d82db58de78f90aa663) - **bench:** refactor to use string interpolation in `lapack/base/claset` [(#10092)](https://github.com/stdlib-js/stdlib/pull/10092) _(by Prajjwal Bajpai, Athan Reines)_
-   [`5064174`](https://github.com/stdlib-js/stdlib/commit/5064174c60795a3122eff919ecdb06e5cbeefbed) - **bench:** refactor to use string interpolation in `lapack/base/clacpy` [(#10091)](https://github.com/stdlib-js/stdlib/pull/10091) _(by Prajjwal Bajpai, Athan Reines)_
-   [`a9a8876`](https://github.com/stdlib-js/stdlib/commit/a9a8876832e118b718fc4e7727774ab017a73ca2) - **bench:** refactor to use string interpolation in `lapack/base/dge-trans` [(#10095)](https://github.com/stdlib-js/stdlib/pull/10095) _(by Prajjwal Bajpai, Athan Reines)_
-   [`9d39628`](https://github.com/stdlib-js/stdlib/commit/9d39628f9f41d0e8115684bc155aaba353ede02e) - **bench:** refactor to use string interpolation in `lapack/base/dlacpy` [(#10097)](https://github.com/stdlib-js/stdlib/pull/10097) _(by Prajjwal Bajpai, Athan Reines)_
-   [`d5bc8be`](https://github.com/stdlib-js/stdlib/commit/d5bc8be211508459a7a6ac0c63a6f9fb3573b82e) - **bench:** refactor to use string interpolation in `lapack/base/claswp` [(#10093)](https://github.com/stdlib-js/stdlib/pull/10093) _(by Prajjwal Bajpai, Athan Reines)_
-   [`8198d19`](https://github.com/stdlib-js/stdlib/commit/8198d196d6af765c7c9c39e4a71fe55713ad3748) - **bench:** refactor to use string interpolation in `lapack/base/dlaset` [(#10099)](https://github.com/stdlib-js/stdlib/pull/10099) _(by Prajjwal Bajpai, Athan Reines)_
-   [`fc043ce`](https://github.com/stdlib-js/stdlib/commit/fc043ce359c6e100fe4d3b7747b2e37234e4bef7) - **bench:** refactor to use string interpolation in `lapack/base/iladlc` [(#10117)](https://github.com/stdlib-js/stdlib/pull/10117) _(by Prajjwal Bajpai, Athan Reines)_
-   [`cc6f4ba`](https://github.com/stdlib-js/stdlib/commit/cc6f4bab257a418105ee8f914e94130c7a3608ea) - **bench:** refactor to use string interpolation in `lapack/base/iladlr` [(#10120)](https://github.com/stdlib-js/stdlib/pull/10120) _(by Prajjwal Bajpai, Athan Reines)_
-   [`50d86a6`](https://github.com/stdlib-js/stdlib/commit/50d86a6882b7d6b0d8506de33c3467102e955e4a) - **bench:** refactor to use string interpolation in `lapack/base/sge-trans` [(#10123)](https://github.com/stdlib-js/stdlib/pull/10123) _(by Prajjwal Bajpai, Athan Reines)_
-   [`401114d`](https://github.com/stdlib-js/stdlib/commit/401114d47c349c8e1e5dd329b747fc0ec2614529) - **bench:** refactor to use string interpolation in `lapack/base/dlaswp` [(#10102)](https://github.com/stdlib-js/stdlib/pull/10102) _(by Prajjwal Bajpai, Athan Reines)_
-   [`f9491c3`](https://github.com/stdlib-js/stdlib/commit/f9491c3fa3b043ed4c0d9ea3141cedfdd4239ee6) - **bench:** refactor to use string interpolation in `lapack/base/dlarf1f` [(#10098)](https://github.com/stdlib-js/stdlib/pull/10098) _(by Prajjwal Bajpai, Athan Reines)_
-   [`fbc802f`](https://github.com/stdlib-js/stdlib/commit/fbc802f7b268582103397618d302eb25afcb0c7f) - **bench:** refactor to use string interpolation in `lapack/base/slacpy` [(#10124)](https://github.com/stdlib-js/stdlib/pull/10124) _(by Prajjwal Bajpai, Athan Reines)_
-   [`fb50958`](https://github.com/stdlib-js/stdlib/commit/fb50958365f133ae79a6caedaa2351be561cfd75) - **bench:** refactor to use string interpolation in `lapack/base/slaswp` [(#10125)](https://github.com/stdlib-js/stdlib/pull/10125) _(by Prajjwal Bajpai, Athan Reines)_
-   [`b2ac230`](https://github.com/stdlib-js/stdlib/commit/b2ac2304fe21c8c482b272646776c591be9282e2) - **bench:** refactor to use string interpolation in `lapack/base/zlacpy` [(#10128)](https://github.com/stdlib-js/stdlib/pull/10128) _(by Prajjwal Bajpai, Athan Reines)_
-   [`648fb21`](https://github.com/stdlib-js/stdlib/commit/648fb21364cce31bee7b94e6aaa2f136b7801f87) - **bench:** refactor to use string interpolation in `lapack/base/zlaset` [(#10129)](https://github.com/stdlib-js/stdlib/pull/10129) _(by Prajjwal Bajpai, Athan Reines)_
-   [`87878e7`](https://github.com/stdlib-js/stdlib/commit/87878e70356befd4c09e8ae67b5b73026c5648b5) - **bench:** refactor to use string interpolation in `lapack/base/zlaswp` [(#10130)](https://github.com/stdlib-js/stdlib/pull/10130) _(by Prajjwal Bajpai, Athan Reines)_
-   [`04ce2a4`](https://github.com/stdlib-js/stdlib/commit/04ce2a4f5679a2075bc2bd37e3c27b0f9cb422f7) - **bench:** refactor to use string interpolation in `lapack/base/dlassq` [(#10100)](https://github.com/stdlib-js/stdlib/pull/10100) _(by Prajjwal Bajpai)_
-   [`208c5bf`](https://github.com/stdlib-js/stdlib/commit/208c5bf44bb87460a2a310e593193970c0366455) - **bench:** refactor to use string interpolation in `lapack/base/dpttrf` [(#10103)](https://github.com/stdlib-js/stdlib/pull/10103) _(by Prajjwal Bajpai)_
-   [`cbd1066`](https://github.com/stdlib-js/stdlib/commit/cbd1066cbd4df6dcb9e699d2fdd94d3447db9e8a) - **bench:** refactor to use string interpolation in `lapack/base/spttrf` [(#10126)](https://github.com/stdlib-js/stdlib/pull/10126) _(by Prajjwal Bajpai)_
-   [`db7bb4c`](https://github.com/stdlib-js/stdlib/commit/db7bb4c8b129e4d082aaa8531cca082603107fe3) - **bench:** refactor to use string interpolation in `lapack/base/zlacgv` [(#10127)](https://github.com/stdlib-js/stdlib/pull/10127) _(by Prajjwal Bajpai)_
-   [`2ed3934`](https://github.com/stdlib-js/stdlib/commit/2ed3934650fc6e9dd7065f21c4de66e3457cc5cb) - **test:** fix argument order and regenerate fixtures _(by Philipp Burckhardt)_
-   [`1c77c62`](https://github.com/stdlib-js/stdlib/commit/1c77c6221a42796e036a3f370732dfec9d579264) - **bench:** refactor to use string interpolation in `lapack/base/clacgv` [(#10088)](https://github.com/stdlib-js/stdlib/pull/10088) _(by Prajjwal Bajpai)_
-   [`143c2b8`](https://github.com/stdlib-js/stdlib/commit/143c2b82010dee7aeff548e4cfdd946fe410b8ee) - **bench:** refactor to use string interpolation in `lapack/base/crot` [(#10094)](https://github.com/stdlib-js/stdlib/pull/10094) _(by Prajjwal Bajpai)_
-   [`4a7457b`](https://github.com/stdlib-js/stdlib/commit/4a7457b1f6ab68883f0501b5c0186a3ddcdea707) - **bench:** refactor to use string interpolation in `lapack/base/dgttrf` [(#10096)](https://github.com/stdlib-js/stdlib/pull/10096) _(by Prajjwal Bajpai)_
-   [`ace22bd`](https://github.com/stdlib-js/stdlib/commit/ace22bd1a1e27e34ee1436e7ed5a82be99584f34) - **bench:** refactor to use string interpolation in `lapack/base/zrot` [(#10131)](https://github.com/stdlib-js/stdlib/pull/10131) _(by Prajjwal Bajpai)_
-   [`5b1c0fd`](https://github.com/stdlib-js/stdlib/commit/5b1c0fd3f21b52b9cf1a791ab74367a08e79b2c8) - **fix:** add missing exports comments _(by Philipp Burckhardt)_
-   [`4026f6b`](https://github.com/stdlib-js/stdlib/commit/4026f6b885a77192ae147c6314c691db8d375f26) - **docs:** add references _(by Athan Reines)_
-   [`1216f34`](https://github.com/stdlib-js/stdlib/commit/1216f342bddf49075c7b29c30bf145f413171344) - **test:** visually group require statements _(by Athan Reines)_
-   [`7d17660`](https://github.com/stdlib-js/stdlib/commit/7d17660137c611ad174f81df229a31f4d3080cbc) - **chore:** fix JavaScript lint errors [(#9690)](https://github.com/stdlib-js/stdlib/pull/9690) _(by Divyanshu)_
-   [`2035f34`](https://github.com/stdlib-js/stdlib/commit/2035f344a1a469278042b7532f034dc6119933b3) - **docs:** add function documentation _(by Athan Reines)_
-   [`bfc8c3a`](https://github.com/stdlib-js/stdlib/commit/bfc8c3a7bcebf1a049c9e457ab440f540fd5c7a9) - **chore:** use one asterisk for license comment in TS files _(by Philipp Burckhardt)_
-   [`4bb46e9`](https://github.com/stdlib-js/stdlib/commit/4bb46e9a4f4421fd250ac065aba2fd7ca8dfa5da) - **chore:** fix JavaScript lint errors [(#9530)](https://github.com/stdlib-js/stdlib/pull/9530) _(by kaushal-kumar-it, Athan Reines)_
-   [`b0962b9`](https://github.com/stdlib-js/stdlib/commit/b0962b916b498ef0d0d510c41857e5169176997c) - **docs:** fix broken Markdown link [(#9249)](https://github.com/stdlib-js/stdlib/pull/9249) _(by Ketan-Ag, Philipp Burckhardt)_
-   [`e5d1aaf`](https://github.com/stdlib-js/stdlib/commit/e5d1aaf69f0990a223bdc568ce6894185587b601) - **docs:** fix broken Markdown link [(#9159)](https://github.com/stdlib-js/stdlib/pull/9159) _(by Manit Roy)_
-   [`fd894a1`](https://github.com/stdlib-js/stdlib/commit/fd894a1a42d580d0ad12ae53ab9596cc44ee1870) - **docs:** fix broken Markdown link [(#9163)](https://github.com/stdlib-js/stdlib/pull/9163) _(by Sujal charati)_
-   [`c569e53`](https://github.com/stdlib-js/stdlib/commit/c569e53a4938ceb02996bc94b8613b42f820df58) - **docs:** update `lapack/base` TypeScript declarations [(#9116)](https://github.com/stdlib-js/stdlib/pull/9116) _(by stdlib-bot)_
-   [`ef3e8f4`](https://github.com/stdlib-js/stdlib/commit/ef3e8f448774d1ad3c657c2b506d0736adf01cee) - **docs:** improve doctests for complex number instances in `lapack/base/crot` [(#8953)](https://github.com/stdlib-js/stdlib/pull/8953) _(by Prajjwal Bajpai, Athan Reines)_
-   [`4d295c9`](https://github.com/stdlib-js/stdlib/commit/4d295c9c9c7d47ed6b9ba728a5f0f70da2338905) - **docs:** improve doctests for complex number instances in `lapack/base/claset` [(#8976)](https://github.com/stdlib-js/stdlib/pull/8976) _(by Divyanshu, Athan Reines)_
-   [`39ae040`](https://github.com/stdlib-js/stdlib/commit/39ae04030bb6dd7785b0d5c60846623815c6818b) - **docs:** improve doctests for complex number instances in `lapack/base/claset` [(#8950)](https://github.com/stdlib-js/stdlib/pull/8950) _(by Sagar Ratna Chaudhary)_
-   [`1dcf101`](https://github.com/stdlib-js/stdlib/commit/1dcf1013f5f6b583f11aa4f33750a549114de858) - **docs:** update example code in namespace TSDoc declarations _(by Philipp Burckhardt)_
-   [`ba34b1b`](https://github.com/stdlib-js/stdlib/commit/ba34b1bfec58f8f265747b73d05a319cde3405e4) - **docs:** improve doctests for complex number instances in `lapack/base/zlacpy` [(#8776)](https://github.com/stdlib-js/stdlib/pull/8776) _(by Sagar Ratna Chaudhary)_
-   [`1491c49`](https://github.com/stdlib-js/stdlib/commit/1491c49bbcf459dbcb011bdd5945b31a27e63510) - **docs:** improve doctests for complex number instances in `lapack/base/zlaset` [(#8753)](https://github.com/stdlib-js/stdlib/pull/8753) _(by Sagar Ratna Chaudhary)_
-   [`01e7bd4`](https://github.com/stdlib-js/stdlib/commit/01e7bd455c657f195c00412a97f3ea6bbef99af9) - **docs:** add missing requires and update example code in TSDoc declarations _(by Philipp Burckhardt)_
-   [`8f8680e`](https://github.com/stdlib-js/stdlib/commit/8f8680e6fa93ee957b3e01bf0efa53c2e8296774) - **docs:** improve doctests for complex number instances in `lapack/base/zrot` [(#8697)](https://github.com/stdlib-js/stdlib/pull/8697) _(by Divyanshu)_
-   [`7267554`](https://github.com/stdlib-js/stdlib/commit/726755434945e98ffc397428019375371e701405) - **docs:** improve doctests for complex number instances in `lapack/base/zlacgv` [(#8696)](https://github.com/stdlib-js/stdlib/pull/8696) _(by Divyanshu)_
-   [`5cf2090`](https://github.com/stdlib-js/stdlib/commit/5cf2090fdc19c61d9de8fe9695ca02c6a9cbb716) - **docs:** improve doctests for complex number instances in `lapack/base/clacgv` [(#8655)](https://github.com/stdlib-js/stdlib/pull/8655) _(by Divyanshu)_
-   [`ac023f1`](https://github.com/stdlib-js/stdlib/commit/ac023f15a988ba37aef2e2aad704ff2aafc94a6e) - **docs:** improve doctests for complex number instances in `lapack/base/clacpy` [(#8657)](https://github.com/stdlib-js/stdlib/pull/8657) _(by Divyanshu)_
-   [`4ebbd97`](https://github.com/stdlib-js/stdlib/commit/4ebbd97f55188dd986e9b98b26972c3729b1f6e4) - **docs:** fix TypeScript declarations doctest lint errors _(by Philipp Burckhardt)_
-   [`5f5bb2d`](https://github.com/stdlib-js/stdlib/commit/5f5bb2d4277a24000b57fb07bc28d821500cd7e8) - **docs:** update namespace table of contents [(#8425)](https://github.com/stdlib-js/stdlib/pull/8425) _(by stdlib-bot, Athan Reines)_
-   [`4655ded`](https://github.com/stdlib-js/stdlib/commit/4655ded021387edd1e516c2d838e49642245bed5) - **docs:** fix import statements [(#8163)](https://github.com/stdlib-js/stdlib/pull/8163) _(by stdlib-bot)_
-   [`b7c2031`](https://github.com/stdlib-js/stdlib/commit/b7c20312491bdcf54ffc681e5fe489b9ba3d059c) - **docs:** clean-up TSDoc declaration comments _(by Philipp Burckhardt)_
-   [`3dc5f1e`](https://github.com/stdlib-js/stdlib/commit/3dc5f1ef335565c05ee4be5878de5b587c7f28d6) - **docs:** fix require paths for complex arrays _(by Philipp Burckhardt)_
-   [`59f6e29`](https://github.com/stdlib-js/stdlib/commit/59f6e29cdc1cbde16ae592fa5c168992d08edbcc) - **feat:** update `lapack/base` TypeScript declarations _(by Philipp Burckhardt)_
-   [`905019c`](https://github.com/stdlib-js/stdlib/commit/905019c024611308865950e3d1dd51c642176e82) - **docs:** fix grammar in function descriptions _(by Philipp Burckhardt)_
-   [`160d653`](https://github.com/stdlib-js/stdlib/commit/160d653473e812a90e424db13db12ef32371c7b1) - **test:** use `strictEqual` assertions _(by Athan Reines)_
-   [`be60b0a`](https://github.com/stdlib-js/stdlib/commit/be60b0a48997f93597eefcfea28c3a722a259035) - **test:** use `strictEqual` assertions _(by Athan Reines)_
-   [`2fc9c1d`](https://github.com/stdlib-js/stdlib/commit/2fc9c1d68b420f4141189fe86685f47b93abeab8) - **docs:** fix copy _(by Athan Reines)_
-   [`15eb448`](https://github.com/stdlib-js/stdlib/commit/15eb448967586685512d4624d5833d39101ad39c) - **docs:** fix copy _(by Athan Reines)_
-   [`d844f8b`](https://github.com/stdlib-js/stdlib/commit/d844f8bdf3d6d6afd15768ba01f7c314203071ce) - **docs:** fix missing parameter _(by Athan Reines)_
-   [`3c008bb`](https://github.com/stdlib-js/stdlib/commit/3c008bbe939586f9738164ce4321d18b92bc9291) - **docs:** fix missing parameter _(by Athan Reines)_
-   [`e93b8b9`](https://github.com/stdlib-js/stdlib/commit/e93b8b9f50227aa7b0d836bf1bb107b8efa82340) - **bench:** fix description _(by Athan Reines)_
-   [`536964f`](https://github.com/stdlib-js/stdlib/commit/536964fb31bba209cb6c1dd6dc113eae08e22252) - **bench:** fix description _(by Athan Reines)_
-   [`18b2372`](https://github.com/stdlib-js/stdlib/commit/18b2372476178bcaa6bd7ddc69396f0e87dc93f2) - **feat:** add missing exports to namespaces _(by Philipp Burckhardt)_
-   [`126ff36`](https://github.com/stdlib-js/stdlib/commit/126ff36b5fd11cbf87771a6a82cd942412cec0cb) - **feat:** add `lapack/base/dlarf1f` [(#7540)](https://github.com/stdlib-js/stdlib/pull/7540) _(by Aayush Khanna, Athan Reines, stdlib-bot)_
-   [`adef3c5`](https://github.com/stdlib-js/stdlib/commit/adef3c5d87679c2b0b50fb8bee3bb91abc1be64a) - **feat:** add `lapack/base/dladiv` [(#7916)](https://github.com/stdlib-js/stdlib/pull/7916) _(by Aayush Khanna, Athan Reines)_
-   [`933ae5e`](https://github.com/stdlib-js/stdlib/commit/933ae5eaa70b01019a3b8880d2666dddbd129298) - **fix:** remove xerbla from namespaces _(by Philipp Burckhardt)_
-   [`5a704e5`](https://github.com/stdlib-js/stdlib/commit/5a704e58579ef5c9ac7599e77c48d8ee07a2fdb5) - **docs:** fix requires in example code _(by Philipp Burckhardt)_
-   [`cedc9bb`](https://github.com/stdlib-js/stdlib/commit/cedc9bb0f92c950200128079cac8ab1da99ec7ed) - **docs:** fix example code _(by Philipp Burckhardt)_
-   [`fb9d401`](https://github.com/stdlib-js/stdlib/commit/fb9d4016b7ae28a2f2a68188eace05bbb9be44ff) - **feat:** add missing functions to namespace _(by Philipp Burckhardt)_
-   [`f344466`](https://github.com/stdlib-js/stdlib/commit/f344466c6dcfb8f52d7f3148acaadd52772938da) - **test:** use .strictEqual() instead of .equal() and fix lint errors _(by Philipp Burckhardt)_
-   [`ce87025`](https://github.com/stdlib-js/stdlib/commit/ce870250efa946b8b1aa693853d6ea6b21c7ff0f) - **docs:** fix package name _(by Athan Reines)_
-   [`59f3ca9`](https://github.com/stdlib-js/stdlib/commit/59f3ca930abd58ce6d8ce9d74f0389b7d7f0e847) - **feat:** add C implementation _(by Athan Reines)_
-   [`c18ed00`](https://github.com/stdlib-js/stdlib/commit/c18ed008ac70f2ad1522ce5ddfd11620ca872995) - **build:** fix configurations _(by Athan Reines)_
-   [`26dc3a2`](https://github.com/stdlib-js/stdlib/commit/26dc3a22951b5f9206b7bcebc35229732f5f0b2b) - **docs:** update docs and fix signature _(by Athan Reines)_
-   [`b798293`](https://github.com/stdlib-js/stdlib/commit/b798293de89c22ced40a44a8bd751736ab2035c5) - **feat:** add initial `lapack/base/xerbla` _(by Athan Reines)_
-   [`9f5cf9c`](https://github.com/stdlib-js/stdlib/commit/9f5cf9c9fa0c7f9d9c967d510d89c15781c66b34) - **feat:** add error codes _(by Athan Reines)_
-   [`f51b061`](https://github.com/stdlib-js/stdlib/commit/f51b061fd0ed716d4c7ea79a49b838234dc55bef) - **fix:** rename symbol to avoid conflict _(by Athan Reines)_
-   [`25ef497`](https://github.com/stdlib-js/stdlib/commit/25ef49759c944e033f329795fe9ada2a5e296e5b) - **feat:** add `lapack/base/shared` _(by Athan Reines)_
-   [`defed16`](https://github.com/stdlib-js/stdlib/commit/defed163077b2e81d04aecb77ad15d14f71b2207) - **chore:** minor clean-up _(by Philipp Burckhardt)_
-   [`c8bf1de`](https://github.com/stdlib-js/stdlib/commit/c8bf1de9e8487400542c53b1f435b607976043b8) - **docs:** fix parameter description _(by Philipp Burckhardt)_
-   [`01d9619`](https://github.com/stdlib-js/stdlib/commit/01d9619612325b9d7a3429a4aa714929762e7beb) - **feat:** add `lapack/base/dlaset` [(#7467)](https://github.com/stdlib-js/stdlib/pull/7467) _(by Aayush Khanna, Athan Reines)_
-   [`e81850c`](https://github.com/stdlib-js/stdlib/commit/e81850c22c77fcaf13fba4e78f93f14088232ae7) - **chore:** minor cleanup in `lapack/base/dgttrf` [(#7383)](https://github.com/stdlib-js/stdlib/pull/7383) _(by Aayush Khanna)_
-   [`58679fa`](https://github.com/stdlib-js/stdlib/commit/58679fa33df1b41d2e4f043a2dce327233c59efa) - **chore:** fix editorconfig lint errors [(#7348)](https://github.com/stdlib-js/stdlib/pull/7348) _(by Deepak Singh, Athan Reines)_
-   [`86ac66b`](https://github.com/stdlib-js/stdlib/commit/86ac66b74c8df1c04407cb4160051621e8ce3da8) - **feat:** add `lapack/base/iladlc` [(#7083)](https://github.com/stdlib-js/stdlib/pull/7083) _(by Aayush Khanna, Athan Reines, stdlib-bot)_
-   [`f3c3d72`](https://github.com/stdlib-js/stdlib/commit/f3c3d72625ae483437a06f9e5f2da38354aa7ef1) - **feat:** add `lapack/base/iladlr` [(#7076)](https://github.com/stdlib-js/stdlib/pull/7076) _(by Aayush Khanna, Athan Reines)_
-   [`fa8250e`](https://github.com/stdlib-js/stdlib/commit/fa8250e71f95a3a9c5be81affa3d7bd634370cd5) - **feat:** add `lapack/base/dlapy3` [(#7144)](https://github.com/stdlib-js/stdlib/pull/7144) _(by Aayush Khanna, Athan Reines)_
-   [`962d072`](https://github.com/stdlib-js/stdlib/commit/962d0727294945bd6570dbe2d7e39625f9469d3a) - **feat:** add `lapack/base/dlapy2` [(#7120)](https://github.com/stdlib-js/stdlib/pull/7120) _(by Aayush Khanna, Athan Reines)_
-   [`54b8104`](https://github.com/stdlib-js/stdlib/commit/54b810456e845ffc01712d66cc773a1613884767) - **feat:** add `lapack/base/dgttrf` [(#5754)](https://github.com/stdlib-js/stdlib/pull/5754) _(by Aayush Khanna, Athan Reines, stdlib-bot)_
-   [`0ab37c0`](https://github.com/stdlib-js/stdlib/commit/0ab37c04acddba037684976cebbfc1b8cb3236cf) - **docs:** update Markdown stdlib package URLs [(#7005)](https://github.com/stdlib-js/stdlib/pull/7005) _(by stdlib-bot)_
-   [`41f4b7a`](https://github.com/stdlib-js/stdlib/commit/41f4b7adff17197d04cc261c774bfb6601cc6e2c) - **feat:** add `lapack/base/claswp` [(#5525)](https://github.com/stdlib-js/stdlib/pull/5525) _(by Aayush Khanna, Athan Reines, stdlib-bot)_
-   [`9ab33f7`](https://github.com/stdlib-js/stdlib/commit/9ab33f74cb00123d6b48bc8b2a9f88ec559b82aa) - **docs:** update copy _(by Athan Reines)_
-   [`12615c0`](https://github.com/stdlib-js/stdlib/commit/12615c0be9064895e7a5838faba15cc871880094) - **refactor:** use base assertion utility _(by Athan Reines)_
-   [`26695c2`](https://github.com/stdlib-js/stdlib/commit/26695c2f08c0c9c6ddd1328c59cb114a046d9adf) - **refactor:** use base assertion utility _(by Athan Reines)_
-   [`d4d6c43`](https://github.com/stdlib-js/stdlib/commit/d4d6c43c17c7f6f732970e77af84a7c15458d3ea) - **refactor:** use base assertion utility _(by Athan Reines)_
-   [`6ee5d86`](https://github.com/stdlib-js/stdlib/commit/6ee5d86e28d4bb75b512759bbbfef694fbbf43f5) - **refactor:** use base assertion utility _(by Athan Reines)_
-   [`f924a93`](https://github.com/stdlib-js/stdlib/commit/f924a93e442b00ae98f7aa3748ff3542a19f6e25) - **refactor:** use base assertion utility _(by Athan Reines)_
-   [`9a5137a`](https://github.com/stdlib-js/stdlib/commit/9a5137ae37881804a20e1d0151022f56294bf466) - **refactor:** use base assertion utility _(by Athan Reines)_
-   [`41a3836`](https://github.com/stdlib-js/stdlib/commit/41a383613580ba43656bad45f30e1b06aa0d14b9) - **refactor:** use base assertion utility _(by Athan Reines)_
-   [`5fa268b`](https://github.com/stdlib-js/stdlib/commit/5fa268b45966db0bf625010a1e5cbda152fbf648) - **refactor:** use base assertion utility _(by Athan Reines)_
-   [`9b301e1`](https://github.com/stdlib-js/stdlib/commit/9b301e1bac9da9445ca8be7a0c56f2af860441eb) - **refactor:** use base assertion utility _(by Athan Reines)_
-   [`41a5543`](https://github.com/stdlib-js/stdlib/commit/41a5543536123a35ef319fcba4abd41fe988b366) - **refactor:** use base assertion utility _(by Athan Reines)_
-   [`969a0c6`](https://github.com/stdlib-js/stdlib/commit/969a0c6cc04e7c76078978c6cccf4353cc22565b) - **refactor:** use base assertion utility _(by Athan Reines)_
-   [`4b5f02d`](https://github.com/stdlib-js/stdlib/commit/4b5f02ddb3812966ea80d980d109c0c1057dea8a) - **docs:** update Markdown stdlib package URLs [(#6874)](https://github.com/stdlib-js/stdlib/pull/6874) _(by stdlib-bot)_
-   [`e7f973d`](https://github.com/stdlib-js/stdlib/commit/e7f973d92279cc05d82c9d330fc2398a80971253) - **feat:** add `lapack/base/zlaswp` [(#5496)](https://github.com/stdlib-js/stdlib/pull/5496) _(by Aayush Khanna, Athan Reines, stdlib-bot)_
-   [`b1e106f`](https://github.com/stdlib-js/stdlib/commit/b1e106f1aff2467f9664914b994c6729c5ac60e7) - **chore:** fix EditorConfig lint errors [(#6278)](https://github.com/stdlib-js/stdlib/pull/6278) _(by Aarya Balwadkar, Athan Reines)_
-   [`126b65d`](https://github.com/stdlib-js/stdlib/commit/126b65dcb129e68acc343fc1d8a2e994334e10c9) - **bench:** fix assertions _(by Athan Reines)_
-   [`5bd0a2b`](https://github.com/stdlib-js/stdlib/commit/5bd0a2b8164e428ec69067e749e061b7e2fd1ecc) - **bench:** fix assertions _(by Athan Reines)_
-   [`a62261a`](https://github.com/stdlib-js/stdlib/commit/a62261a346f429f3cf49a0a295cfaaea5a4912ee) - **docs:** fix variable name in example [(#5524)](https://github.com/stdlib-js/stdlib/pull/5524) _(by Aayush Khanna)_
-   [`28597c6`](https://github.com/stdlib-js/stdlib/commit/28597c67e5bf9e6646b608edd04fd808c567d652) - **docs:** fix require paths and add missing semicolon [(#5055)](https://github.com/stdlib-js/stdlib/pull/5055) _(by Mohammad Bin Aftab)_
-   [`e5782a6`](https://github.com/stdlib-js/stdlib/commit/e5782a67226e46dbef397279304e4a579c681f3f) - **docs:** fix missing semicolon _(by Athan Reines)_
-   [`6520c92`](https://github.com/stdlib-js/stdlib/commit/6520c92cd3c0204571844bd070a5236aaafad822) - **docs:** fix require paths _(by Athan Reines)_
-   [`8e8437c`](https://github.com/stdlib-js/stdlib/commit/8e8437c92781ac1873dc5df96daae1ef17a2ce1f) - **feat:** update namespace TypeScript declarations [(#4843)](https://github.com/stdlib-js/stdlib/pull/4843) _(by stdlib-bot)_
-   [`063163f`](https://github.com/stdlib-js/stdlib/commit/063163f04276c85b781b5e58e0e8853ac3b36f0c) - **docs:** update namespace table of contents [(#4845)](https://github.com/stdlib-js/stdlib/pull/4845) _(by stdlib-bot)_
-   [`9267e0f`](https://github.com/stdlib-js/stdlib/commit/9267e0f2c35f15ccb49402d319c33c2166f96a03) - **docs:** fix examples _(by Athan Reines)_
-   [`7d6c7bf`](https://github.com/stdlib-js/stdlib/commit/7d6c7bfc92ea3ef1a4da39f835c89688f085fdf8) - **test:** remove general use of absolute tolerance _(by Athan Reines)_
-   [`5672a23`](https://github.com/stdlib-js/stdlib/commit/5672a237940993661dadb9023f27f08e93683ad0) - **feat:** add `crot` to namespace _(by Athan Reines)_
-   [`19972bb`](https://github.com/stdlib-js/stdlib/commit/19972bbd6ddf6bf8b7fbc8f61c9da84e73483da6) - **feat:** add `lapack/base/crot` _(by Athan Reines)_
-   [`4906ee2`](https://github.com/stdlib-js/stdlib/commit/4906ee23b843a9f5ebd78f9633b084185a40a0d7) - **docs:** fix link _(by Athan Reines)_
-   [`e3e0057`](https://github.com/stdlib-js/stdlib/commit/e3e00577fef54536138a13f9e599b60fe0547605) - **docs:** update description _(by Athan Reines)_
-   [`a242756`](https://github.com/stdlib-js/stdlib/commit/a2427567611f02b499c66554c1c9e8a8f8a544f5) - **feat:** add `claset` to namespace _(by Athan Reines)_
-   [`c1fef06`](https://github.com/stdlib-js/stdlib/commit/c1fef0653287db93debf75a4475ef93b62c16b8c) - **feat:** add `lapack/base/claset` _(by Athan Reines)_
-   [`0ea6420`](https://github.com/stdlib-js/stdlib/commit/0ea64206c3b8854aaca5ff13c232ed4d3c2d5d56) - **test:** rename file _(by Athan Reines)_
-   [`f573882`](https://github.com/stdlib-js/stdlib/commit/f57388233077a1f529e5744dca454771dd6e8393) - **docs:** update examples _(by Athan Reines)_
-   [`dd448bb`](https://github.com/stdlib-js/stdlib/commit/dd448bb3ad2a1f8aa801a7964623a64995057fdf) - **docs:** update examples _(by Athan Reines)_
-   [`5b6f583`](https://github.com/stdlib-js/stdlib/commit/5b6f583e159597ae59fd1c5e4e9efa598748f8d1) - **feat:** add `clacgv` to namespace _(by Athan Reines)_
-   [`c86f3f7`](https://github.com/stdlib-js/stdlib/commit/c86f3f7864422879b7ac4979586fab81ac45d3dc) - **style:** align comments _(by Athan Reines)_
-   [`308244a`](https://github.com/stdlib-js/stdlib/commit/308244a528bc55e3c9a5807fc448f5b094ff468a) - **bench:** use single-precision utilities _(by Athan Reines)_
-   [`0599ed1`](https://github.com/stdlib-js/stdlib/commit/0599ed151008140acb46e6a100de0bb77b1245fe) - **feat:** add `lapack/base/clacgv` _(by Athan Reines)_
-   [`7c68b0f`](https://github.com/stdlib-js/stdlib/commit/7c68b0fbbde33f65af2d235f664bf338887cfd39) - **feat:** add `zrot` to namespace _(by Athan Reines)_
-   [`67683bb`](https://github.com/stdlib-js/stdlib/commit/67683bbcbd33517be6b1d8a750ad55c9b198c32b) - **feat:** add `zlaset` to namespace _(by Athan Reines)_
-   [`a882f1a`](https://github.com/stdlib-js/stdlib/commit/a882f1a1bb423c18084cfe2fc8d0a434611cd859) - **feat:** add `zlacpy` to namespace _(by Athan Reines)_
-   [`80ea14a`](https://github.com/stdlib-js/stdlib/commit/80ea14ae09c92bb326136f001d4890853734e48d) - **feat:** add `zlacgv` to namespace _(by Athan Reines)_
-   [`9d0a679`](https://github.com/stdlib-js/stdlib/commit/9d0a6798f51283afb4b99f61cd37c9f1e68b0d24) - **feat:** add `slaswp` to namespace _(by Athan Reines)_
-   [`46b8aef`](https://github.com/stdlib-js/stdlib/commit/46b8aefeb4a07b47bb9e97f339aafb4ebce06cb6) - **feat:** add `sgetrans` to namespace _(by Athan Reines)_
-   [`45eaf02`](https://github.com/stdlib-js/stdlib/commit/45eaf02b738da38753ecd7c45ed29129f6ae149b) - **feat:** add `dlamch` to namespace _(by Athan Reines)_
-   [`847f30e`](https://github.com/stdlib-js/stdlib/commit/847f30ea0c4d5429f65f246df28f810132549a3e) - **feat:** add `dgetrans` to namespace _(by Athan Reines)_
-   [`83dfeb3`](https://github.com/stdlib-js/stdlib/commit/83dfeb39a53c5a78f7487527cdbe80222bff9b26) - **feat:** add `clacpy` to namespace _(by Athan Reines)_
-   [`769cda1`](https://github.com/stdlib-js/stdlib/commit/769cda16d60b1f56bc6289d889fede8934dd75db) - **feat:** add `lapack/base/clacpy` _(by Athan Reines)_
-   [`8995729`](https://github.com/stdlib-js/stdlib/commit/8995729d86baba1711ca5c1305ebca1bb990f3ff) - **feat:** add `lapack/base/zlaset` [(#4789)](https://github.com/stdlib-js/stdlib/pull/4789) _(by Ricky Reusser, Athan Reines)_
-   [`4e3292d`](https://github.com/stdlib-js/stdlib/commit/4e3292d5f4d82776caafbe046d8ee4a423faee4f) - **feat:** add `lapack/base/zlacgv` [(#4725)](https://github.com/stdlib-js/stdlib/pull/4725) _(by Ricky Reusser, Athan Reines)_
-   [`86163ea`](https://github.com/stdlib-js/stdlib/commit/86163ea9143a5f40e58f1d5c7307eaa07a64a39c) - **feat:** add `lapack/base/zrot` [(#4772)](https://github.com/stdlib-js/stdlib/pull/4772) _(by Ricky Reusser, Athan Reines, stdlib-bot)_
-   [`1024672`](https://github.com/stdlib-js/stdlib/commit/10246726f20f36d6322d74160e6f4d54805b02e4) - **docs:** update namespace TypeScript declaration comments [(#4729)](https://github.com/stdlib-js/stdlib/pull/4729) _(by stdlib-bot)_
-   [`5e9a3e9`](https://github.com/stdlib-js/stdlib/commit/5e9a3e996d3494379ad6396856ee3a1fd0c06a61) - **feat:** add `lapack/base/zlacpy` [(#4703)](https://github.com/stdlib-js/stdlib/pull/4703) _(by Ricky Reusser, Athan Reines, stdlib-bot)_
-   [`59f2160`](https://github.com/stdlib-js/stdlib/commit/59f2160b0a5fb8d0449b564d58feb5fd16c4e4f0) - **docs:** update examples _(by Athan Reines)_
-   [`2e48726`](https://github.com/stdlib-js/stdlib/commit/2e48726f243a6aec47a6c1e748cfd0faefea9216) - **docs:** update examples _(by Athan Reines)_
-   [`1f5d811`](https://github.com/stdlib-js/stdlib/commit/1f5d811a759c1604e8620a12fad29dde86bfff50) - **docs:** update examples _(by Athan Reines)_
-   [`cd9b87d`](https://github.com/stdlib-js/stdlib/commit/cd9b87d4d39f80c98731c2612e3b7d5017e3f367) - **docs:** update examples _(by Athan Reines)_
-   [`d7896b5`](https://github.com/stdlib-js/stdlib/commit/d7896b570f2252c464c3ac25222e4d7602401e20) - **docs:** update examples _(by Athan Reines)_
-   [`3fdc2ab`](https://github.com/stdlib-js/stdlib/commit/3fdc2abb2fc6e512e08489a24513abff4db6e347) - **docs:** update examples _(by Athan Reines)_
-   [`0db19ee`](https://github.com/stdlib-js/stdlib/commit/0db19eee3d3827e40cdbb9098fcec66205925d15) - **docs:** improve example clarity _(by Athan Reines)_
-   [`9dc7363`](https://github.com/stdlib-js/stdlib/commit/9dc736335ae16107240ffb47284ff93e7e15e826) - **docs:** improve example clarity _(by Athan Reines)_
-   [`610eff4`](https://github.com/stdlib-js/stdlib/commit/610eff41484d40b5bce72d51099b624c55955ee9) - **docs:** update examples _(by Athan Reines)_
-   [`dc62ca4`](https://github.com/stdlib-js/stdlib/commit/dc62ca45415b32347eb7354a12c01a9b5bb5c436) - **docs:** update examples _(by Athan Reines)_
-   [`685d5e1`](https://github.com/stdlib-js/stdlib/commit/685d5e1c76b6685eb27fa43e96755f3aa08856a7) - **test:** update test values to resolve ambiguity in expected values _(by Athan Reines)_
-   [`b24284b`](https://github.com/stdlib-js/stdlib/commit/b24284bcc4a781d2ef01efc6bb1f0c8fd631dcb3) - **test:** improve test values to resolve ambiguity in expected values _(by Athan Reines)_
-   [`321e49e`](https://github.com/stdlib-js/stdlib/commit/321e49e9965648f1b5eb6a840fe454959af0ec49) - **docs:** add missing periods to list items _(by Philipp Burckhardt)_
-   [`e4a53d5`](https://github.com/stdlib-js/stdlib/commit/e4a53d5816f5918f7c7fc5135dce21d676835eca) - **docs:** update related packages sections [(#4399)](https://github.com/stdlib-js/stdlib/pull/4399) _(by stdlib-bot)_
-   [`6c020d3`](https://github.com/stdlib-js/stdlib/commit/6c020d33665c4aec232196fd86214b296ddc7d36) - **chore:** use relative paths to load package.json file _(by Philipp Burckhardt)_
-   [`8b1548f`](https://github.com/stdlib-js/stdlib/commit/8b1548fb45c1ff131f5edac20cb984344a2d28ec) - **feat:** update namespace TypeScript declarations [(#3190)](https://github.com/stdlib-js/stdlib/pull/3190) _(by stdlib-bot, Philipp Burckhardt)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 16 people contributed to this release. Thank you to the following contributors:

-   Aarya Balwadkar
-   Aayush Khanna
-   Athan Reines
-   Deepak Singh
-   Divyanshu
-   Karan Anand
-   Ketan-Ag
-   Manit Roy
-   Mohammad Bin Aftab
-   Philipp Burckhardt
-   Prajjwal Bajpai
-   Pratik
-   Ricky Reusser
-   Sagar Ratna Chaudhary
-   Sujal charati
-   kaushal-kumar-it

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.1.3">

## 0.1.3 (2024-11-05)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.1.2">

## 0.1.2 (2024-11-05)

<section class="features">

### Features

-   [`536f5db`](https://github.com/stdlib-js/stdlib/commit/536f5dbb8b2170a59f8a0c0181d85889181d8a99) - add `lapack/base/dlamch` [(#2568)](https://github.com/stdlib-js/stdlib/pull/2568)

</section>

<!-- /.features -->

<section class="commits">

### Commits

<details>

-   [`abf0407`](https://github.com/stdlib-js/stdlib/commit/abf040787f6598438b0100a729a8331b7f80f62f) - **chore:** resolve lint errors in TS files _(by Philipp Burckhardt)_
-   [`08f9c1a`](https://github.com/stdlib-js/stdlib/commit/08f9c1af6dee1cc36cda84b10230500e75d53ff5) - **chore:** minor clean-up _(by Philipp Burckhardt)_
-   [`e0cef99`](https://github.com/stdlib-js/stdlib/commit/e0cef995e884021db3001dc1a3cfef0ca7b368c2) - **style:** remove extra spaces for regular expressions in publish script _(by Philipp Burckhardt)_
-   [`536f5db`](https://github.com/stdlib-js/stdlib/commit/536f5dbb8b2170a59f8a0c0181d85889181d8a99) - **feat:** add `lapack/base/dlamch` [(#2568)](https://github.com/stdlib-js/stdlib/pull/2568) _(by Pranav Goswami, Athan Reines)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 3 people contributed to this release. Thank you to the following contributors:

-   Athan Reines
-   Philipp Burckhardt
-   Pranav Goswami

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.1.1">

## 0.1.1 (2024-08-18)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.1.0">

## 0.1.0 (2024-08-17)

<section class="features">

### Features

-   [`6515b3b`](https://github.com/stdlib-js/stdlib/commit/6515b3b3faa2faafefa945c04e5c6edb6596d5d7) - add `lapack/base/sge-trans` [(#2786)](https://github.com/stdlib-js/stdlib/pull/2786)
-   [`cd5ad1c`](https://github.com/stdlib-js/stdlib/commit/cd5ad1cf89fe37a15b6192b6b2961aeb0470803f) - add `lapack/base/dge-trans` [(#2734)](https://github.com/stdlib-js/stdlib/pull/2734)
-   [`3646d49`](https://github.com/stdlib-js/stdlib/commit/3646d490449e83e4db4130b6a16544674550f5c7) - add `lapack/base/slaswp` [(#2757)](https://github.com/stdlib-js/stdlib/pull/2757)
-   [`febbe2e`](https://github.com/stdlib-js/stdlib/commit/febbe2ea07112261b50174ddaf03322374680fdc) - add `slacpy` and `spttrf` to namespace
-   [`5e01b28`](https://github.com/stdlib-js/stdlib/commit/5e01b28c0cb96ba9d76ded9757788973a46d19c5) - add `lapack/base/spttrf` [(#2724)](https://github.com/stdlib-js/stdlib/pull/2724)
-   [`ba0f3a0`](https://github.com/stdlib-js/stdlib/commit/ba0f3a07b022febd62d4f5f9616dff0c1648bf5a) - add `lapack/base/slacpy` [(#2716)](https://github.com/stdlib-js/stdlib/pull/2716)
-   [`0b89aa1`](https://github.com/stdlib-js/stdlib/commit/0b89aa1ac2df073fcf9dd05960881f352d8920e5) - update namespace TypeScript declarations [(#2710)](https://github.com/stdlib-js/stdlib/pull/2710)
-   [`82d3d97`](https://github.com/stdlib-js/stdlib/commit/82d3d97793a601775bf76dfcac3a5e1c0748af44) - update namespace TypeScript declarations [(#2697)](https://github.com/stdlib-js/stdlib/pull/2697)
-   [`fbfb30f`](https://github.com/stdlib-js/stdlib/commit/fbfb30f07c232a40946da12ba5d461b713d096f3) - add `dlassq` to namespace
-   [`8c74427`](https://github.com/stdlib-js/stdlib/commit/8c744275aab38f442c551777ce376b2a89a4be6c) - add `lapack/base/dlassq` [(#2668)](https://github.com/stdlib-js/stdlib/pull/2668)
-   [`5f94431`](https://github.com/stdlib-js/stdlib/commit/5f94431c127c93408f96c48a992085738c3b780f) - update namespace TypeScript declarations [(#2690)](https://github.com/stdlib-js/stdlib/pull/2690)
-   [`7d399c6`](https://github.com/stdlib-js/stdlib/commit/7d399c672b81b82818a91f4f4bb2ca505481cf5a) - add `dpttrf` to namespace
-   [`0630400`](https://github.com/stdlib-js/stdlib/commit/0630400bbf2b87197035c768e37a9ec6430db6b8) - add `lapack/base/dpttrf` [(#2578)](https://github.com/stdlib-js/stdlib/pull/2578)
-   [`c325e6a`](https://github.com/stdlib-js/stdlib/commit/c325e6ae798f7f103a3c375b045b39edde818958) - add `dlacpy` to namespace
-   [`6953aae`](https://github.com/stdlib-js/stdlib/commit/6953aae41e500330c26a43137b417d523ffdaaeb) - add `lapack/base/dlacpy` [(#2548)](https://github.com/stdlib-js/stdlib/pull/2548)
-   [`6e4b9eb`](https://github.com/stdlib-js/stdlib/commit/6e4b9ebc31d9629446019e37e31bfe9b180b675c) - update namespace TypeScript declarations [(#2681)](https://github.com/stdlib-js/stdlib/pull/2681)
-   [`812e033`](https://github.com/stdlib-js/stdlib/commit/812e0334a74ea13f3e0bf0e3ed3453c1933f8d43) - remove `order` argument from `ndarray` method
-   [`86ce889`](https://github.com/stdlib-js/stdlib/commit/86ce8890194313ebee3f047d19ea4d0f24d87c3d) - update namespace TypeScript declarations [(#2591)](https://github.com/stdlib-js/stdlib/pull/2591)
-   [`ff4b81e`](https://github.com/stdlib-js/stdlib/commit/ff4b81e8b31931fe7e80cf303b0090e447f0cb56) - add `lapack` namespace
-   [`429f55b`](https://github.com/stdlib-js/stdlib/commit/429f55b9db74ca8b92c02636c360819a93c0189f) - add `lapack/base` namespace
-   [`f2dfdb3`](https://github.com/stdlib-js/stdlib/commit/f2dfdb389aadc142ce36367e92e5492b082eef0a) - add `lapack/base/dlaswp` [(#2483)](https://github.com/stdlib-js/stdlib/pull/2483)

</section>

<!-- /.features -->

<section class="breaking-changes">

### BREAKING CHANGES

-   [`812e033`](https://github.com/stdlib-js/stdlib/commit/812e0334a74ea13f3e0bf0e3ed3453c1933f8d43): remove `order` argument from `ndarray` method

    -   To migrate, users should drop the `order` argument when invoking
        the `ndarray` method.

</section>

<!-- /.breaking-changes -->

<section class="commits">

### Commits

<details>

-   [`df3ed1e`](https://github.com/stdlib-js/stdlib/commit/df3ed1ee7fdc62c9f49bfa38eb1df240fb752a6e) - **docs:** update namespace ToCs _(by Athan Reines)_
-   [`6515b3b`](https://github.com/stdlib-js/stdlib/commit/6515b3b3faa2faafefa945c04e5c6edb6596d5d7) - **feat:** add `lapack/base/sge-trans` [(#2786)](https://github.com/stdlib-js/stdlib/pull/2786) _(by Pranav Goswami, Athan Reines)_
-   [`584cd8d`](https://github.com/stdlib-js/stdlib/commit/584cd8d5bd602d00d51219203ad3dabf472dde01) - **docs:** fix description _(by Athan Reines)_
-   [`cd5ad1c`](https://github.com/stdlib-js/stdlib/commit/cd5ad1cf89fe37a15b6192b6b2961aeb0470803f) - **feat:** add `lapack/base/dge-trans` [(#2734)](https://github.com/stdlib-js/stdlib/pull/2734) _(by Pranav Goswami, Athan Reines)_
-   [`3646d49`](https://github.com/stdlib-js/stdlib/commit/3646d490449e83e4db4130b6a16544674550f5c7) - **feat:** add `lapack/base/slaswp` [(#2757)](https://github.com/stdlib-js/stdlib/pull/2757) _(by Pranav Goswami, Athan Reines)_
-   [`febbe2e`](https://github.com/stdlib-js/stdlib/commit/febbe2ea07112261b50174ddaf03322374680fdc) - **feat:** add `slacpy` and `spttrf` to namespace _(by Athan Reines)_
-   [`5e01b28`](https://github.com/stdlib-js/stdlib/commit/5e01b28c0cb96ba9d76ded9757788973a46d19c5) - **feat:** add `lapack/base/spttrf` [(#2724)](https://github.com/stdlib-js/stdlib/pull/2724) _(by Pranav Goswami, Athan Reines)_
-   [`ba0f3a0`](https://github.com/stdlib-js/stdlib/commit/ba0f3a07b022febd62d4f5f9616dff0c1648bf5a) - **feat:** add `lapack/base/slacpy` [(#2716)](https://github.com/stdlib-js/stdlib/pull/2716) _(by Pranav Goswami, Athan Reines)_
-   [`e712640`](https://github.com/stdlib-js/stdlib/commit/e71264067123dab80b4f387574583d3c176523d9) - **docs:** fix offset types _(by Athan Reines)_
-   [`0b89aa1`](https://github.com/stdlib-js/stdlib/commit/0b89aa1ac2df073fcf9dd05960881f352d8920e5) - **feat:** update namespace TypeScript declarations [(#2710)](https://github.com/stdlib-js/stdlib/pull/2710) _(by stdlib-bot, Athan Reines)_
-   [`c832f7e`](https://github.com/stdlib-js/stdlib/commit/c832f7e4303d3c12421e10e06b6c1136ff12fca3) - **docs:** update namespace table of contents [(#2698)](https://github.com/stdlib-js/stdlib/pull/2698) _(by stdlib-bot, Athan Reines)_
-   [`82d3d97`](https://github.com/stdlib-js/stdlib/commit/82d3d97793a601775bf76dfcac3a5e1c0748af44) - **feat:** update namespace TypeScript declarations [(#2697)](https://github.com/stdlib-js/stdlib/pull/2697) _(by stdlib-bot, Athan Reines)_
-   [`4569092`](https://github.com/stdlib-js/stdlib/commit/4569092bbdf8eaed25eb429f4f51a77ab24947dc) - **docs:** update namespace table of contents [(#2692)](https://github.com/stdlib-js/stdlib/pull/2692) _(by stdlib-bot, Philipp Burckhardt)_
-   [`fbfb30f`](https://github.com/stdlib-js/stdlib/commit/fbfb30f07c232a40946da12ba5d461b713d096f3) - **feat:** add `dlassq` to namespace _(by Athan Reines)_
-   [`8c74427`](https://github.com/stdlib-js/stdlib/commit/8c744275aab38f442c551777ce376b2a89a4be6c) - **feat:** add `lapack/base/dlassq` [(#2668)](https://github.com/stdlib-js/stdlib/pull/2668) _(by Pranav Goswami, Athan Reines)_
-   [`e67b649`](https://github.com/stdlib-js/stdlib/commit/e67b6490ac632a30e2dac27b33d078230181cc6f) - **docs:** update namespace table of contents [(#2691)](https://github.com/stdlib-js/stdlib/pull/2691) _(by stdlib-bot, Athan Reines)_
-   [`5f94431`](https://github.com/stdlib-js/stdlib/commit/5f94431c127c93408f96c48a992085738c3b780f) - **feat:** update namespace TypeScript declarations [(#2690)](https://github.com/stdlib-js/stdlib/pull/2690) _(by stdlib-bot, Athan Reines)_
-   [`7d399c6`](https://github.com/stdlib-js/stdlib/commit/7d399c672b81b82818a91f4f4bb2ca505481cf5a) - **feat:** add `dpttrf` to namespace _(by Athan Reines)_
-   [`0630400`](https://github.com/stdlib-js/stdlib/commit/0630400bbf2b87197035c768e37a9ec6430db6b8) - **feat:** add `lapack/base/dpttrf` [(#2578)](https://github.com/stdlib-js/stdlib/pull/2578) _(by Pranav Goswami, Athan Reines)_
-   [`c325e6a`](https://github.com/stdlib-js/stdlib/commit/c325e6ae798f7f103a3c375b045b39edde818958) - **feat:** add `dlacpy` to namespace _(by Athan Reines)_
-   [`6953aae`](https://github.com/stdlib-js/stdlib/commit/6953aae41e500330c26a43137b417d523ffdaaeb) - **feat:** add `lapack/base/dlacpy` [(#2548)](https://github.com/stdlib-js/stdlib/pull/2548) _(by Pranav Goswami, Athan Reines)_
-   [`04b258f`](https://github.com/stdlib-js/stdlib/commit/04b258f50b436e95832b6d6d4d892cee5aa36ed3) - **docs:** update definition _(by Athan Reines)_
-   [`d61d3f5`](https://github.com/stdlib-js/stdlib/commit/d61d3f5ad8faab321a3ac0159f9b04f6aca4a2bd) - **docs:** fix comments _(by Athan Reines)_
-   [`6e4b9eb`](https://github.com/stdlib-js/stdlib/commit/6e4b9ebc31d9629446019e37e31bfe9b180b675c) - **feat:** update namespace TypeScript declarations [(#2681)](https://github.com/stdlib-js/stdlib/pull/2681) _(by stdlib-bot, Philipp Burckhardt)_
-   [`812e033`](https://github.com/stdlib-js/stdlib/commit/812e0334a74ea13f3e0bf0e3ed3453c1933f8d43) - **feat:** remove `order` argument from `ndarray` method _(by Athan Reines)_
-   [`86ce889`](https://github.com/stdlib-js/stdlib/commit/86ce8890194313ebee3f047d19ea4d0f24d87c3d) - **feat:** update namespace TypeScript declarations [(#2591)](https://github.com/stdlib-js/stdlib/pull/2591) _(by stdlib-bot, Athan Reines)_
-   [`c067b6c`](https://github.com/stdlib-js/stdlib/commit/c067b6c990c99b8f4cf315b5378af8574098962b) - **docs:** update namespace table of contents [(#2576)](https://github.com/stdlib-js/stdlib/pull/2576) _(by stdlib-bot, Philipp Burckhardt)_
-   [`ff4b81e`](https://github.com/stdlib-js/stdlib/commit/ff4b81e8b31931fe7e80cf303b0090e447f0cb56) - **feat:** add `lapack` namespace _(by Athan Reines)_
-   [`429f55b`](https://github.com/stdlib-js/stdlib/commit/429f55b9db74ca8b92c02636c360819a93c0189f) - **feat:** add `lapack/base` namespace _(by Athan Reines)_
-   [`f2dfdb3`](https://github.com/stdlib-js/stdlib/commit/f2dfdb389aadc142ce36367e92e5492b082eef0a) - **feat:** add `lapack/base/dlaswp` [(#2483)](https://github.com/stdlib-js/stdlib/pull/2483) _(by Pranav Goswami, Athan Reines)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 3 people contributed to this release. Thank you to the following contributors:

-   Athan Reines
-   Philipp Burckhardt
-   Pranav Goswami

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

