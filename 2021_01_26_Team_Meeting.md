## Biweekly Team Meetings 

Place: [Discord General voice channel](https://discord.gg/ZFF4jbg)  
Time: Tuesday Jan 26 at 20:00 UTC

Attendees: afilini, justinmoon, Murch, notmandatory, tcharding, thunderbiscuit

### General
* @afinili BDK [`v0.3.0`](https://github.com/bitcoindevkit/bdk/tree/release/0.3.0) release
* @RCasatta blog post series ["Fee estimation for light-clients"](https://bitcoindevkit.org/blog/2021/01/fee-estimation-for-light-clients-part-1/)
* Bitcoin Core [`0.21.0` released](https://bitcoincore.org/en/releases/0.21.0/)

### BDK

#### [Open PRs](https://github.com/bitcoindevkit/bdk/pulls?q=is%3Apr+is%3Aopen+sort%3Acreated-asc)
* @RCasatta Compact filters balance example [#211](https://github.com/bitcoindevkit/bdk/pull/211) • Draft
* @LLFourn [wallet] Transaction creation overhaul [#258](https://github.com/bitcoindevkit/bdk/pull/258)
* @notmandatory [ci] Update start-core.sh to create default wallet for bitcoind 0.21.0 [#269](https://github.com/bitcoindevkit/bdk/pull/269) • Draft
* @afilini [signer] Add `Signer::id()` and impl `Eq` for `dyn Signer` [#270](https://github.com/bitcoindevkit/bdk/pull/270)
* @afilini Add a function to return the version of BDK at runtime [#271](https://github.com/bitcoindevkit/bdk/pull/271)
* @notmandatory [keys] Add mnemonic_to_master helper function [#272](https://github.com/bitcoindevkit/bdk/pull/272) 
* @afilini Fix the crate version in `src/lib.rs` [#273](https://github.com/bitcoindevkit/bdk/pull/273)
* @afilini [keys] Improve the API of `DerivableKey`[#274](https://github.com/bitcoindevkit/bdk/pull/274)

#### [Closed PRs (7)](https://github.com/bitcoindevkit/bdk/pulls?q=is%3Apr+is%3Aclosed+sort%3Acreated-asc+closed%3A2021-01-12..2021-01-26+)

#### [New Issues](https://github.com/bitcoindevkit/bdk/issues?q=is%3Aissue+is%3Aopen+sort%3Acreated-asc+created%3A2021-01-12..2021-01-26+)

* @afilini Upgrade dependencies [#266](https://github.com/bitcoindevkit/bdk/issues/266)
* @notmandatory Electrum tests failing with bitcoind 0.21.0 tests [#267](https://github.com/bitcoindevkit/bdk/issues/267)
* @thomaseizinger `nakamoto` backend [#268](https://github.com/bitcoindevkit/bdk/issues/268)

#### [Closed Issues](https://github.com/bitcoindevkit/bdk/issues?q=is%3Aissue+is%3Aclosed+sort%3Acreated-asc+closed%3A2021-01-12..2021-01-26+)

### BDK-CLI

#### [Open PRs](https://github.com/bitcoindevkit/bdk-cli/pulls?q=is%3Apr+is%3Aopen+sort%3Acreated-asc)

#### [Closed PRs (2)](https://github.com/bitcoindevkit/bdk-cli/pulls?q=is%3Apr+is%3Aclosed++sort%3Acreated-asc+created%3A2021-01-12..2021-01-26+)

#### [New Issues](https://github.com/bitcoindevkit/bdk-cli/issues?q=is%3Aissue+is%3Aopen+sort%3Acreated-asc+created%3A2021-01-12..2021-01-26+)

* @notmandatory Show better error message when wallet descriptor changes [#11](https://github.com/bitcoindevkit/bdk-cli/issues/11)
* @thunderbiscuit Add subcommand to break out of the repl enhancement [#12](https://github.com/bitcoindevkit/bdk-cli/issues/12)

### BDK-JNI

#### [Open PRs](https://github.com/bitcoindevkit/bdk-jni/pulls?q=is%3Apr+is%3Aopen+sort%3Acreated-asc)

#### [Closed PRs (0)](https://github.com/bitcoindevkit/bdk-jni/pulls?q=is%3Apr+is%3Aclosed++sort%3Acreated-asc+created%3A2021-01-12..2021-01-26+)

#### [New Issues](https://github.com/bitcoindevkit/bdk-jni/issues?q=is%3Aissue+is%3Aopen+sort%3Acreated-asc+created%3A2021-01-12..2021-01-26+) 

* @notmandatory Upgrade `bdk` version to "^0.3" enhancement [#24](https://github.com/bitcoindevkit/bdk-jni/issues/24)
* @thunderbiscuit Questions around building library for server-side Kotlin/Java [#25](https://github.com/bitcoindevkit/bdk-jni/issues/25)
    
### BDWallet (USC Student Team)

* No team this semester 🙁