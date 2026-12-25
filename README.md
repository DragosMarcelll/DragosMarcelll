<div align="center">
  <img src="./assets/banner.png" alt="zerovexz — security research, malware analysis, reverse engineering, DeFi exploit post-mortems" width="100%" />
</div>

<h1 align="center">Hey, I'm zerovexz</h1>

<p align="center">
  <b>Security research &bull; Malware analysis &bull; Reverse engineering &bull; DeFi exploit post-mortems</b>
</p>

<p align="center">
  <a href="https://github.com/zerovexz?tab=repositories"><img src="https://img.shields.io/badge/public%20repos-10-00d9ff?style=flat-square&logo=github&logoColor=white" alt="Public repos" /></a>
  <img src="https://img.shields.io/badge/2026%20DeFi%20hacks-59%20folders-7c5cff?style=flat-square" alt="2026 DeFi hacks" />
  <img src="https://img.shields.io/badge/writeups-incremental%20%26%20reproducible-ff5ca8?style=flat-square" alt="Writeups" />
</p>

---

### About

I break down things that were built to be hidden: malware on Windows and inside Minecraft mods, and the smart-contract bugs behind DeFi hacks. I write things down so another analyst can reproduce them: root cause first, code and transactions second, detection and lessons last.

- **Malware analysis** — PE triage, Ghidra walkthroughs, Java/Fabric mods, string deobfuscation, C2 reconstruction
- **DeFi security research** — incident databases, root-cause breakdowns, exploit flows, losses, source transaction links
- **Detection engineering** — YARA rules, host artifacts, and practical defensive guidance
- **Tooling** — Python analysis scripts, string decoders, proof-of-concept verifiers

### Featured projects

| Project | What it is |
| --- | --- |
| **[defi-security-incidents](https://github.com/zerovexz/defi-security-incidents)** | Combined DeFi security archive: **821 incident reports**, **713 hack cards**, **147 deep dives**, and **59 folder-per-hack attack cards** for 2026 — loss, chain, attack class, root cause, and source links for every hack. |
| **[bombaystealer-analysis](https://github.com/zerovexz/bombaystealer-analysis)** | Ghidra walkthrough of a Discord-distributed stealer: runtime string decoding, named-object coordination, persistence path, IOCs, and a defensive removal script. |
| **[silentnet-analysis](https://github.com/zerovexz/silentnet-analysis)** | Fabric-disguised Java RAT/infostealer with blockchain C2 resolution, recovered source modules, a reconstructed C2 panel, and verification PoCs. |
| **[weedhack-analysis](https://github.com/zerovexz/weedhack-analysis)** | Two-stage Minecraft MaaS payload: string deobfuscation, helper mappings, reconstructed Stage 1 mod, decompiled Stage 2 sources, and original sample jars. |
| **[jevil-analysis](https://github.com/zerovexz/jevil-analysis)** | Work-in-progress notes on the Jevil MaaS family, based on public reporting and starter detection ideas. |
| **[pe-triage](https://github.com/zerovexz/pe-triage)** | Dependency-free static triage for PE executables: layout, section entropy, and import analysis. |

### Latest: 2026 DeFi hack tracker

[`latest-hacks/`](https://github.com/zerovexz/defi-security-incidents/tree/main/latest-hacks) is one folder per incident for every hack in the 2026 database (Jan -> Jul 2026, 59 hacks). Each folder carries:

```text
2026-07-03_Hinkal_ProoflessDepositBypass_ETH/
├── README.md   # date, chain, loss, attack class, root cause, summary, source tx links
└── meta.json   # the same fields, machine-readable
```

The full write-up for each hack lives in [`incident-database/2026/`](https://github.com/zerovexz/defi-security-incidents/tree/main/incident-database/2026), with quick-reference cards in [`hacks-reproduce/database/2026.md`](https://github.com/zerovexz/defi-security-incidents/blob/main/hacks-reproduce/database/2026.md). Credits to the original compilers are in the [archive README](https://github.com/zerovexz/defi-security-incidents#provenance--credit); the upstream projects and [DeFiHackLabs](https://github.com/SunWeb3Sec/DeFiHackLabs) are also forked/starred here.

### How I write

1. **Pick the target** — a sample, a panel, a protocol, or a hack worth understanding.
2. **Map the mechanics** — strings, storage, calldata, transactions, the actual path of value.
3. **Prove it** — minimal PoC or on-chain evidence, never just speculation.
4. **Turn it into defense** — detections, invariants, remediation notes, and a clear write-up.

### Toolbox

<p>
  <img src="https://img.shields.io/badge/Ghidra-ff5c8a?style=for-the-badge" alt="Ghidra" />
  <img src="https://img.shields.io/badge/YARA-00d9ff?style=for-the-badge" alt="YARA" />
  <img src="https://img.shields.io/badge/Python-7c5cff?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Java-ff9f43?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Solidity-363636?style=for-the-badge&logo=solidity&logoColor=white" alt="Solidity" />
  <img src="https://img.shields.io/badge/Ethereum-3c3c3d?style=for-the-badge&logo=ethereum&logoColor=white" alt="Ethereum" />
  <img src="https://img.shields.io/badge/Git-f05033?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
</p>

---

<div align="center">
  <br />
  <i>"Know the binary. Follow the chain. Write it down."</i>
  <br /><br />
  <a href="https://github.com/zerovexz/defi-security-incidents">DeFi archive</a>
  &nbsp;&bull;&nbsp;
  <a href="https://github.com/zerovexz/bombaystealer-analysis">Malware writeups</a>
  &nbsp;&bull;&nbsp;
  <a href="https://github.com/zerovexz?tab=repositories">All repos</a>
</div>
