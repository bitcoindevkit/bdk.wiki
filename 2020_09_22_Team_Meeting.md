## Biweekly Team Meetings 

Place: [Discord General voice channel](https://discord.gg/ZFF4jbg)  
Time: Tuesday Sept 22 at 17:00 UTC

Attendees: @afilini, @0xvaccaro, @jrawsthorne, @justinmoon, @Raj, @remyers, @thunderbiscuit , @willcl_ark 

### Introductions
* Introduce @afilini , @0xvaccaro , @Steve Myers
* Team introduced themselves and discussed BDK interests 

### News 
* BDK repos and web site switch to Magical Bitcoin, Magical Bitcoin renamed to BDK
* Discord

### BDK
* @afilini  did a overview of core modules and new work in progress: 
   * database, storage of cached block data
   * blockchain, pluggable block data providers 
   * descriptor,  builds on rust-miniscript to provide extended descriptors
   * WIP: blockchain/compact_filters
   * WIP: Descriptor templates, generic key types PR#92
*  New contributors can play with BDK via repl tool
*  Testing and additional docs always needed, good first issues in github
*  Team should discuss bug and missing features in development channel and create new github issues 

### BDK-JNI
 Recently upgraded gradle version and to JDK15 
 retested on mac OSX , need to verify build works on Windows, Linux
 Also good first issues in github

### Magical Bitcoin
 Example apps and tutorials for using BDK, BDK-JNI, BDK-IOS?
 @Steve Myers  is working on building out Android-App example
 Need to update website
 USC Team starting to build app