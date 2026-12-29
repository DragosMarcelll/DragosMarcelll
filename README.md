<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="zerovexz" width="100%">
</picture>

I work on DeFi security and do some malware analysis. AI helps with the technical work in these projects.

### DeFi security

- [**defi-defense-lab**](https://github.com/zerovexz/defi-defense-lab): vulnerable contracts, tests that attack them, and fixed versions
- [**defi-audit-framework**](https://github.com/zerovexz/defi-audit-framework): command-line tool that runs security checks on DeFi code
- [**defi-exploit-atlas**](https://github.com/zerovexz/defi-exploit-atlas): 821 exploit reports, sorted.

### Malware analysis

- [**silentnet-field-report**](https://github.com/zerovexz/silentnet-field-report): stealer that reads its server address from a smart contract
- [**weedhack-breakdown**](https://github.com/zerovexz/weedhack-breakdown): stealer hidden in a fake game mod
- [**bombay-stealer-casefile**](https://github.com/zerovexz/bombay-stealer-casefile): Windows stealer generated from a web panel
- [**rat-check**](https://github.com/zerovexz/rat-check): checks Java mods for malware without running them
- [**takedowns**](takedowns.md): abuse reports I sent against these malware campaigns and the replies

### Security reports and fixes

- [QuantumLauncher advisory](https://github.com/Mrmayman/quantumlauncher/security/advisories/GHSA-pgw3-gw47-qq2r) (high): a malicious modpack could write files outside the game folder. Fixed in 0.6.0, credited to me. Found with AI help.
- 3 more reports sent privately: 1 accepted, 2 waiting for review. Details after they're fixed.
- [Slither pull request](https://github.com/crytic/slither/pull/3195): updates its list of known Solidity compiler bugs (waiting for review)
- [Solhint pull request](https://github.com/protofire/solhint/pull/829): accepts Solidity 0.9.0 by default (waiting for review)
