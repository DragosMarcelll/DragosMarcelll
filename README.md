<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="zerovexz" width="100%">
</picture>

I report the servers that Minecraft stealers send stolen data to, and I'm learning how DeFi hacks work by rebuilding them.

I'm still early. AI does most of the technical work in these repos: I pick the problems, direct it and publish the result.

## Takedowns

Fake copies of a Minecraft mod I had worked on were spreading stealers. In January 2026 I reported two Cloudflare Workers that were collecting the stolen data, and Cloudflare restricted both.

<a href="takedowns.md"><img src="assets/takedowns/a24370eba22ed588.png" alt="Cloudflare's reply to report a24370eba22ed588: We have restricted access to the reported URL(s)." width="620"></a>

[All the reports and replies](takedowns.md), including the one that was rejected.

## Malware

Some Minecraft stealers ask a smart contract where their server is, so taking down one domain doesn't stop them.

- [**weedhack-breakdown**](https://github.com/zerovexz/weedhack-breakdown): a two-stage loader that finds its server through Ethereum
- [**silentnet-field-report**](https://github.com/zerovexz/silentnet-field-report): a stealer that does the same through Polygon
- [**bombay-stealer-casefile**](https://github.com/zerovexz/bombay-stealer-casefile): a stealer taken apart in Ghidra
- [**pe-triage**](https://github.com/zerovexz/pe-triage): a quick first look at a Windows program without running it

## DeFi

- [**defi-defense-lab**](https://github.com/zerovexz/defi-defense-lab): broken contracts next to fixed ones, with tests that show the attack. It also has a price-move detector, which caught 3 of 6 past attacks it wasn't designed around. Built with Claude.
- [**defi-audit-framework**](https://github.com/zerovexz/defi-audit-framework): runs security checks on DeFi code and saves the evidence. Built with ChatGPT.
- [**defi-exploit-atlas**](https://github.com/zerovexz/defi-exploit-atlas): 821 incident reports, reorganised so they're easier to search. The research is by kismp123 and s0sta.
