## Biweekly Team Meetings 

Place: [Discord General voice channel](https://discord.gg/ZFF4jbg)  
Time: Tuesday Oct 20 at 20:00 UTC

Attendees: @afilini, @jraswthorne, @justinmoon, @LLFourn, @notmandatory, @RCasatta, @remyers

### General
* New meeting time
  * Next team meeting: 
  * Moved one hour up
  * Nov 3 @ 20:00 UTC 
  * https://everytimezone.com/s/dd52ad96
  * See .ics calendar file in discord `general` channel
* Release plan/process
  * 1-3 mo / 1-2 wk feature freeze
  * Will start after next release
* LDK integration
  * Antoine working on RPC impl right now
  * PSBT or descriptors?
  * Need to monitor project and see how integration will work

### BDK

#### Open PRs
* @notmandatory WIP: Add more descriptor tests #115
* @ulrichard Allow to define static fees for transactions. Fixes #137

#### Recent PRs closed
* @notmandatory [ci] create github actions “Continuous Integration” workflow #117
* @afilini Add a Discord badge to the README #122
* @afilini Bump rust-bitcoin to 0.25 #123
* @notmandatory [ci] Fix clippy warnings and enable clippy check #125
* @afilini [blockchain] Fix receiving a coinbase using Electrum/Esplora #129
* @LLForurn Use collect to avoid iter unwrapping Options #130
* @LLFourn @afilini Implement the improvements to `CoinSelectionAlgorithm` #132
* @Murch will also review
* @afilini [wallet] Default to SIGHASH_ALL if not specified #135

#### Recent Issues opened or updated
* @shesek (@notmandatory reopened) Bitcoin wallet tracker (bwt) client #88
* @Xekyo Add oldest first selection next to largest first selections #120
* @notmandatory Fix clippy warnings for optional features #126
* @notmandatory Unable to derive output scripts from hardened child #134
* @ulrichard absolute fee #137

#### New Issues
* @jrawsthorne Taproot / Schnorr #63, tracking rust-bitcoin/rust-bitcoin#503
* Create new cli-wallet project based on bdk/example and WASM

### BDK-JNI

#### Recent issues opened
* @afilini Switch to GitHub actions #7
* @notmandatory generation random mnemonic #12
* @notmandatory generation descriptor key from random or mnemonic #13
* @notmandatory construct wallet from template and descriptor key #14
    
### BDWallet (USC Student Team)
* Will be ready for testing this week
* 3 more weeks to complete project
