## Biweekly Team Meetings 

Place: [Discord General voice channel](https://discord.gg/ZFF4jbg)  
Time: Tuesday Jan 12 at 20:00 UTC

Attendees: afilini, fode, justinmoon, LLFourn, Murch, notmandatory, RCasatta, remyers, sebx2a, thunderbiscuit

### General
* `bdk-cli` [`0.1.0` release](https://github.com/bitcoindevkit/bdk-cli/releases/tag/v0.1.0)
* @danielabrozzoni speaking at [BitDevsLA Jan 21st](https://bitdevsla.org/socratic-seminar-17/)
* @remyers, @willcl_ark, and @fode [HRF Grant](https://bitcoinmagazine.com/articles/human-rights-foundation-provides-grants-to-specter-lot49)
* @afilini preparing next [monthly release](https://github.com/bitcoindevkit/bdk/blob/master/DEVELOPMENT_CYCLE.md) for BDK [`v0.3.0`](https://github.com/bitcoindevkit/bdk/tree/release/0.3.0)  
* @murch [bech32 vs bech32m](https://bitcoin.stackexchange.com/questions/100434/what-is-the-difference-between-native-segwit-and-bech32) and tracking [taproot support](https://github.com/rust-bitcoin/rust-bitcoin/issues/503)

### BDK

#### [Open PRs](https://github.com/bitcoindevkit/bdk/pulls?q=is%3Apr+is%3Aopen+sort%3Acreated-asc)
* @justinmoon [wallet] Add "needed" and "available" metadata to Error::Insufficient… [#173](https://github.com/bitcoindevkit/bdk/pull/173)
* @justinmoon [blockchain] Upgrade tokio [#174](https://github.com/bitcoindevkit/bdk/pull/174) • Draft
* @RCasatta Compact filters balance example [#211](https://github.com/bitcoindevkit/bdk/pull/211) • Draft
* @LLFourn [wallet] Transaction creation overhaul [#258](https://github.com/bitcoindevkit/bdk/pull/258)
* @RCasatta Permit to not set timeout in ElectrumBlockchainConfig [#263](https://github.com/bitcoindevkit/bdk/pull/258) • Draft
* @afilini descriptor: Use `DescriptorError` instead of `Error` when reasonable [#264](https://github.com/bitcoindevkit/bdk/pull/264)

#### [Closed PRs (23)](https://github.com/bitcoindevkit/bdk/pulls?q=is%3Apr+is%3Aclosed+sort%3Acreated-asc+closed%3A2020-12-15..2021-01-12+)

#### [New Issues](https://github.com/bitcoindevkit/bdk/issues?q=is%3Aissue+is%3Aopen+sort%3Acreated-asc+created%3A2020-12-15..2021-01-12+)

* @notmandatory Determine approach for language bindings [#232](https://github.com/bitcoindevkit/bdk/issues/232) 
* @domegabri feature request: unconfirmed balances [#238](https://github.com/bitcoindevkit/bdk/issues/238)
* @notmandatory Update github actions CI workflow to also check code in doc comments [ci] [#239](https://github.com/bitcoindevkit/bdk/issues/239)
* @afilini Reduce build time for `docs.rs` [bug] [#244](https://github.com/bitcoindevkit/bdk/issues/244)
* @afilini Make `timeout` optional in `ElectrumBlockchainConfig` [bug] [#246](https://github.com/bitcoindevkit/bdk/issues/246)
* @afilini Generate docs for the `async-interface` on docs.rs [#247](https://github.com/bitcoindevkit/bdk/issues/247)
* @LLFourn TxBuilder should validate `add_utxo` early [#251](https://github.com/bitcoindevkit/bdk/issues/251)
* @RCasatta Redeposit should check address reuse [#253](https://github.com/bitcoindevkit/bdk/issues/253)
* @RCasatta Signing a PSBT already signed with the same key [#254](https://github.com/bitcoindevkit/bdk/issues/254)
* @LLFourn Inconsistent checking of RBF rules [#256](https://github.com/bitcoindevkit/bdk/issues/256)
* @afilini impl `Eq` for `Signer` [#261](https://github.com/bitcoindevkit/bdk/issues/261)

#### [Closed Issues](https://github.com/bitcoindevkit/bdk/issues?q=is%3Aissue+is%3Aclosed+sort%3Acreated-asc+closed%3A2020-12-15..2021-01-12+)

### BDK-CLI

#### [Open PRs](https://github.com/bitcoindevkit/bdk-cli/pulls?q=is%3Apr+is%3Aopen+sort%3Acreated-asc)

#### [Closed PRs (5)](https://github.com/bitcoindevkit/bdk-cli/pulls?q=is%3Apr+is%3Aclosed++sort%3Acreated-asc+created%3A2020-12-15..2021-01-12+)

#### [New Issues](https://github.com/bitcoindevkit/bdk-cli/issues?q=is%3Aissue+is%3Aopen+sort%3Acreated-asc+created%3A2020-12-15..2021-01-12+)

* @github-actions RUSTSEC-2020-0016: `net2` crate has been deprecated; use `socket2` instead [#6](https://github.com/bitcoindevkit/bdk-cli/issues/6)
* @afilini Update instructions to install the `repl` [#7](https://github.com/bitcoindevkit/bdk-cli/issues/7)

### BDK-JNI

#### [Open PRs](https://github.com/bitcoindevkit/bdk-jni/pulls?q=is%3Apr+is%3Aopen+sort%3Acreated-asc)

#### [Closed PRs (0)](https://github.com/bitcoindevkit/bdk-jni/pulls?q=is%3Apr+is%3Aclosed++sort%3Acreated-asc+created%3A2020-12-15..2021-01-12+)

#### [New Issues](https://github.com/bitcoindevkit/bdk-jni/issues?q=is%3Aissue+is%3Aopen+sort%3Acreated-asc+created%3A2020-12-15..2021-01-12+) 
    
### BDWallet (USC Student Team)

* Spring term starts Jan 15