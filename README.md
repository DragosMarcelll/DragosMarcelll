<img src="./assets/banner.svg" alt="zerovexz, DeFi and on-chain security. A Solidity withdraw function with a reentrancy bug: ETH is sent before the balance is set to zero." width="100%">

I'm into DeFi security. What hooked me is that a protocol can hold millions, one line runs in the wrong order, and it's all gone in a single transaction that anyone can open and read afterwards. I'm learning to read those transactions and find the line.

The bugs I keep coming back to: reentrancy (the read-only kind too), price oracles with flash loans, access control, and replayed signatures on bridges.

The write-ups below were put together with a lot of help from ChatGPT and other AI tools, on top of public sources. Read them as collected research, not solo findings.

### Takedown reports

- [**Takedown reports, January to March 2026**](takedowns.md): fake mods spreading stealers, what I reported and what came of it. Cloudflare restricted two Workers that were receiving stolen data.

### Malware that phones home through a smart contract

Some Minecraft stealers don't hardcode their server. They ask a contract where to connect, so taking a domain down doesn't stop them.

- [**silentnet-field-report**](https://github.com/zerovexz/silentnet-field-report): a stealer that looks up its server through a Polygon contract
- [**weedhack-breakdown**](https://github.com/zerovexz/weedhack-breakdown): a two-stage loader doing the same thing on Ethereum

### DeFi hacks

- [**defi-defense-lab**](https://github.com/zerovexz/defi-defense-lab): reentrancy, flash-loan oracle manipulation, and a front-runnable initializer, each as a broken contract, a fixed one, and a Foundry test that exploits the first and proves the second holds. Built with Claude, which wrote the code and tests.
- [**defi-exploit-atlas**](https://github.com/zerovexz/defi-exploit-atlas): 821 incident reports, arranged so you can go from a short card to the transaction trail. The research is by kismp123 and s0sta, I reorganised it.
- [**defi-audit-framework**](https://github.com/zerovexz/defi-audit-framework): a toolkit for running security checks against DeFi code and exporting the evidence. Built with ChatGPT over many sessions; Claude screened it for secrets and verified its tests before it went up.

### Other things

- [**pe-triage**](https://github.com/zerovexz/pe-triage): a quick first look at a Windows executable without running it. Built with an AI coding assistant.
- [**bombay-stealer-casefile**](https://github.com/zerovexz/bombay-stealer-casefile): taking a stealer apart in Ghidra

### Next

Learning every contract in defi-defense-lab well enough to explain and fix it
myself, then studying real past incidents.
