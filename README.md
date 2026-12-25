<img src="./assets/banner.svg" alt="zerovexz, DeFi security. Illustrative call trace of a reentrancy attack." width="100%">

### hey, I'm zerovexz

Student in Bucharest, learning DeFi security. What got me into it: a protocol can hold millions, one line runs in the wrong order, and the money leaves in a single transaction that anyone can read on-chain afterwards. I'm learning to read those transactions and find the line.

#### what I'm studying

| bug class | the question I ask |
| --- | --- |
| reentrancy (read-only too) | what can run before state is updated? |
| price oracles + flash loans | who can move this price inside one transaction? |
| access control | who is actually allowed to call this? |
| bridges + signatures | can this message be replayed or forged? |

#### what I built

[**pe-triage**](https://github.com/zerovexz/pe-triage): a small Python tool for a first look at a Windows executable without running it (sections, entropy, imports). Not DeFi, this is my reverse engineering side. Built with an AI coding assistant.

#### where I learn from

- [DeFiHackLabs](https://github.com/SunWeb3Sec/DeFiHackLabs): real hacks reproduced in Foundry
- [s0sta/DeFi-Hacks-Reproduce](https://github.com/s0sta/DeFi-Hacks-Reproduce): root causes, one card per hack
- [kismp123/DeFi-Security-Incident](https://github.com/kismp123/DeFi-Security-Incident): longer incident write-ups

#### next

Reproducing hacks in Foundry myself and writing up what I got wrong on the way.
