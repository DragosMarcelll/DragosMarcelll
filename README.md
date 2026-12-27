<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="zerovexz" width="100%">
</picture>

My main focus is DeFi security: how protocols get exploited, how to fix the bug, and how to spot the attack. I have also done some malware analysis.

AI does most of the technical work in these projects. I choose the problems, direct the work and publish it.

### DeFi security

- [**defi-defense-lab**](https://github.com/zerovexz/defi-defense-lab): three vulnerable practice contracts, a working attack on each, and the fixed versions. Includes a detector for price manipulation. Built with Claude.
- [**defi-audit-framework**](https://github.com/zerovexz/defi-audit-framework): command-line tool that runs security checks on DeFi code and saves the results. Built with ChatGPT.
- [**defi-exploit-atlas**](https://github.com/zerovexz/defi-exploit-atlas): 821 exploit reports from 2020 to 2026, sorted by year and type of bug. Research by kismp123 and s0sta.

### Malware analysis

- [**silentnet**](https://github.com/zerovexz/silentnet-field-report): stealer that finds its server through a Polygon smart contract
- [**weedhack**](https://github.com/zerovexz/weedhack-breakdown): Java stealer that takes game logins and loads a second stage
- [**bombay**](https://github.com/zerovexz/bombay-stealer-casefile): Windows stealer generated from a web panel
- [**rat-check**](https://github.com/zerovexz/rat-check): checks Java mods for malware without running them

### Takedowns

I reported fake download sites and the servers receiving stolen data. Cloudflare restricted two of the servers, and Lovable accepted two reports about a fake site it was hosting. [Reports and replies](takedowns.md)
