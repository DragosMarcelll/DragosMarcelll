<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="zerovexz" width="100%">
</picture>

I work on DeFi security and do some malware analysis. AI helps with the technical work in these projects.

### Takedowns

**4 Cloudflare reports, all 4 ended with access restricted**, cutting off two servers that were receiving stolen data. A fake download site I reported to its host also went offline, though it came back hours later.

[**Read the reports and Cloudflare's replies**](takedowns.md)

### Vulnerability reports

**[QuantumLauncher: high severity, published](https://github.com/Mrmayman/quantumlauncher/security/advisories/GHSA-pgw3-gw47-qq2r)**
A malicious modpack could write files outside the game folder. Fixed in 0.6.0, and I'm credited.

3 more reports sent privately: 1 accepted, 2 waiting for review. Details will be posted after they're fixed.

### Fixes to security tools

- [Slither pull request](https://github.com/crytic/slither/pull/3195): updates its list of known Solidity compiler bugs (waiting for review)
- [Solhint pull request](https://github.com/protofire/solhint/pull/829): accepts Solidity 0.9.0 by default (waiting for review)

### DeFi security

- [**defi-defense-lab**](https://github.com/DragosMarcelll/defi-defense-lab): vulnerable contracts, tests that attack them, and fixed versions
- [**defi-audit-framework**](https://github.com/DragosMarcelll/defi-audit-framework): command-line tool that runs multiple security checks on DeFi code
- [**defi-exploit-atlas**](https://github.com/DragosMarcelll/defi-exploit-atlas): 821 exploit reports, sorted.

### Malware analysis

- [**silentnet-field-report**](https://github.com/DragosMarcelll/silentnet-field-report): NEW stealer that reads its server address from a smart contract (NEW)
- [**weedhack-breakdown**](https://github.com/DragosMarcelll/weedhack-breakdown): stealer hidden in a fake java game mods (OLD)
- [**bombay-stealer-casefile**](https://github.com/DragosMarcelll/bombay-stealer-casefile): Windows stealer generated from a web panel (NEW)
- [**rat-check**](https://github.com/DragosMarcelll/rat-check): checks Java mods for malware without running them
