## Biweekly Team Meetings 

Place: [Discord General voice channel](https://discord.gg/ZFF4jbg)  
Time: Tuesday Dec 1 at 20:00 UTC

Attendees: 

### General
* `0.2.0` release 
  * need to finish docs and tests
  * mark incomplete modules as "experimental"
  * see [project board](https://github.com/bitcoindevkit/bdk/projects/1)
  * release notes
* Blog Posts
  * https://bitcoindevkit.org/blog/
  * "Descriptors in the wild" By Gabriele Domenichini

### BDK

#### Open PRs 
* @justinmoon [wallet] Add "needed" and "available" metadata to Error::Insufficient #173
* @justinmoon [blockchain] Upgrade tokio #174 (Draft)
* @afilini Add a flag to fill-in `PSBT_GLOBAL_XPUB`, expose `--offline_signers` in the CLI #200
* @LLFourn Add experimental add_foreign_utxo to TxBuilder #202 (Draft)
* @notmandatory Update `cli.rs` to use `structopt` and add missing docs, add TODOs for other missing_docs #203 (Draft)

#### Closed PRs

* @LLFourn Return UTXO struct from coin selection #159
* @RCasatta Sync #166
* @afilini Switch to "mainline" rust-miniscript #167
* @justinmoon [wallet] Add witness and redeem scripts to PSBT outputs #169
* @LLFourn Eagerly finalize inputs #171
* @justinmoon [wallet] Don't wrap SignersContainer arguments in Arc #172
* @Rcasatta Make request to esplora in parallel #178
* @RCasatta pin cc version because last breaks rocksdb build #182
* @RCasatta cargo audit in CI #184
* @LLFourn Fix to at least bitcoin ^0.25.2 #187
* @LLFourn Remove trait bounds on Wallet struct #188
* @afilini Update dependencies #190
* @Rcasatta use electrum-client updated #191
* @justinmoon [blockchain] Update compact block filter user agent #196
* @LLFourn [wallet] Add wallet.network() #201 by LLFourn

#### New Issues

* @justinmoon Tests fail to compile for WASM target bug tests #175
* @afilini More private sync using Electrum enhancement module-blockchain #176
* @RCasatta Progress as numerator/denominator enhancement module-blockchain #177
* @notmandatory Investigate using `testcontainers-rs` in github-actions CI tests ci #179
* @LLFourn Make it easy to fund your wallet in bdk enhancement module-wallet tests #180
* @afilini Remove pinned `cc` crate bug #183
* @github-actions RUSTSEC-2020-0016: `net2` crate has been deprecated; use `socket2` instead #186
* @notmandatory Add missing docs #192
* @notmandatory Test the descriptor policy module #193
* @notmandatory Add "experimenal" feature and require it for experimenal features #195
* @remyers Validate block header data from multiple public data sources #198
* @benma PSBT missing PSBT_IN_NON_WITNESS_UTXO and PSBT_GLOBAL_XPUB fields - add support to add those in the repl CLI #199
* @justinmoon no_std support #205

#### Closed Issues

* @RCasatta Change electrum client to use `get_history` instead of `listunspent` #140
* @RCasatta Add GitHub action to do security audit on dependencies #116
* @notmandatory Test the descriptor module #101
* @afilini RUSTSEC-2020-0036: failure is officially deprecated/unmaintained #185

### rust-electrum-client

### Open PRs
* @sgeisler WIP: Implement balance-fetching for derivable descriptors #22

### Closed PRs
* @RCasatta Minor #28
* @afilini SSL over socks5 #26
* @RCasatta Config #27

### BDK-JNI

#### Open PRs
* @thunderbiscuit Update Readme #22 (Draft)

#### Closed PRs
* @notmandatory Add CONTRIBUTING.md and CHANGELOG.md #20

#### New Issues
* @thunderbiscuit Small feedback on the readme #21
    
### BDWallet (USC Student Team)

#### General
* Finished final presentation
* @notmandatory todo blog post with link to demo video
* Plan to continue with new team in Spring term

#### Closed PRs
* @remyers fix amount parsing and btcusd fetching from withdraw fragment #25
* @remyers hook up electrumProxy setting for using socks5 proxy with Tor or Mesh #24
* @notmandatory Remove large image blobs #23
* @remyers remove unused/unneeded utility code #20