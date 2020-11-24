## Biweekly Team Meetings 

Place: [Discord General voice channel](https://discord.gg/ZFF4jbg)  
Time: Tuesday Nov 17 at 20:00 UTC

Attendees: afilini, justinmoon, LLFourn, moneyball, Murch, notmandatory, RCasatta, thunderbiscuit

### General
* roadmap process (deferred to future meeting)
  * team vision and goals (`bdk` and other libs )
  * min viable for `0.1.0`
  * min viable for future milestones
  * publishing (github, web)

* release process (deferred to future meeting)
  * [semantic versioning](https://semver.org/)
  * stable & experimental features 
  * manual and automated testing
  * dependency security check
  * feature flags vs external libs
  * tags and branches
  * release notes, docs, examples 
  * publishing (crates.io, maven)

### BDK

#### Open PRs 
* @RCassatta Sync #166
* @afilini Switch to "mainline" rust-miniscript #167 • Draft  
* @justinmoon [wallet] Add witness and redeem scripts to PSBT outputs #169 
* @LLFourn Eagerly finalize inputs #171
* @justinmoon [wallet] Don't wrap SignersContainer arguments in Arc #172

#### Closed PRs
* @danielabrozzoni [wallet] Add branch and bound coin selection #148
* @afilini [wallet] Take both spending policies into account in create_tx #158
* @afilini [wallet] Use the branch-and-bound cs by default #162
* @afilini [keys] impl `GeneratableKey` for `bitcoin::PrivateKey` #163
* @notmandatory [ci] Remove actions-rs, cleanup names #170 
* @LLForn Return UTXO struct from coin selection #159

#### New Issues
* @danielabrozzoni How to calculate TXIN_BASE_WEIGHT? #160
* @LLFourn Upgrade to tokio 0.3 #161
* @LLFourn InsufficientFunds should include more information enhancement module-wallet #164
* @LLFourn Futures returned in library are not send #165 

#### Closed Issues
* @notmandatory Add CI job to calculate and publish test coverage metrics good first issue tests #119
* @afilini Add the branch and bound coin selection enhancement module-wallet #48
* @afilini Remove `ACTIONS_ALLOW_UNSECURE_COMMANDS` from the CI bug ci #168 

### rust-electrum-client

### Open PRs
* @sgeisler WIP: Implement balance-fetching for derivable descriptors #22
* @afilini SSL over socks5 #26

### Closed PRs
* @shesek Allow to initialize SSL clients with an existing TcpStream #25 

### BDK-JNI

#### Open PRs
* @notmandatory Fix multithread #17 
* @notmandatory Enable github actions ci pipeline #18 

#### New Issues
* @notmandatory Update error handling with `thiserror` macro #16 
    
### BDWallet (USC Student Team)

#### Highlights of recent commits
* @notmandatory Fix sync related crash on init and balance screen 4cb5c3d
* @ethanasm Replace javascript price graph with Bitstamp quote API data and removed BalanceFragment progress bars

#### New Issues
* @notmandatory Fix crash in withdraw fragment bug #16 
