## Biweekly Team Meetings 

Place: [Discord General voice channel](https://discord.gg/ZFF4jbg)  
Time: Tuesday Nov 3 at 20:00 UTC

Attendees: afilini, danielabrozzoni, Gus, justinmoon, LLFourn, moneyball, Murch, notmandatory, RCasatta, remyers, shesek, thunderbiscuit, ulrichard

### General
* wiki notes
* @justinmoon Junction and multisig wallets
* @shesek BWT --descriptor
* Riccardo joining in Nov

### BDK

#### Open PRs
* @danielabrozzoni [wallet] Add branch and bound coin selection #148
* @afilini [wallet] Split `send_all` into `set_single_recipient` and `drain_wallet` #149
* @notmandatory [ci] Add code coverage github actions workflow #150
* @LLForn Stop Arc<Box<dyn Thing>> signers and address validators and make them Send + Sync

#### Closed PRs
* @ulrichard allow to definie static fees for transactions. Fixes #137 #138
* @LLForn explicit manual selection with `manually_selected_only` #141
* @Xekyo Rename DumbCS to LargestFirstCoinSelection #145
* @notmandatory Add descriptor tests for dsl and template macros, checksum #115
* @notmandatory [CI] Enable clippy and tests for optional features by default #152
* @Xekyo Update coin selection terminology #146
* @RCassatta [repl] add max_addresses param in sync #154

#### New Issues
* @afilini Split `TxBuilder::send_all()` into `set_single_recipient` and `drain_wallet` #142
* @afilini Split `Capability::AccurateFees` into `MempoolFees` and `HistoricalFees` #143
* @LLFourn `add_utxo` with unconfirmed output will be used in `bump_fee` in violation of RBF rules #144
* @afilini Move change creation/addition inside `CoinSelectionAlgorithm` #147
* @LLFourn TxBuilder::add_psbt #153
* @notmandatory Support sortedmulti descriptor expression #155

#### Closed Issues
* @ulrichard absolute fee #137
* @afinili Consider making the CI run `cargo test` instead of `cargo check` #151

### BDK-JNI

#### WIP Issue
* @notmandatory Switch to GitHub actions #7
    
### BDWallet (USC Student Team)

#### Highlights of recent commits
* @notmandatory add build variants for testnet (dev) and regtest (local)
* @notmandatory Add Bitstamp TickerService, use in BalanceFragment
* @ethanasm Sat / Btc conversion display working
* @lazertazer cleanup & document a bit
* @zhan307 Fixed can not shared address bug
* @zhan307 Embded bitcoin graph
* @ethanasm Number formatting on balance page + web widget uses Bitstamp price
* @ethanasm Sending functionality now working

#### New Issues
* @ethanasm Two exceptions from app.sync() #12
