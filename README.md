<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="zerovexz" width="100%">
</picture>

I'm mostly into DeFi security. One wrong price can empty a protocol in seconds, and I want to get good at catching it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/attack-dark.svg">
  <img src="assets/attack-light.svg" alt="Price of the INV token after each trade. 48 normal trades, then one that makes it 56 times higher." width="100%">
</picture>

This one really happened. On 2 April 2022 a single trade made the INV token look 56 times more expensive. About 13 seconds later the attacker borrowed around $15 million from Inverse Finance against that fake price.

I ran the detector from my DeFi lab on the recorded trades. It caught the attack, but it also went off 29 times before it, so it's still way too jumpy for a small pool like this. [The full case is here.](https://github.com/zerovexz/defi-defense-lab/blob/main/docs/case_inverse.md)

### DeFi

[**defi-defense-lab**](https://github.com/zerovexz/defi-defense-lab) is where that detector lives. It also has three contracts you can rob, and fixed versions where the same attack fails.

[**defi-audit-framework**](https://github.com/zerovexz/defi-audit-framework) runs a bunch of security checks on DeFi code from one command line.

[**defi-exploit-atlas**](https://github.com/zerovexz/defi-exploit-atlas) is 821 hack reports, sorted so you can actually find things. The research is by kismp123 and s0sta, not me.

### Malware

A friend got hacked and sent me the file. It was [**WeedHack**](https://github.com/zerovexz/weedhack-breakdown), a stealer dressed up as a game mod. I've also looked into [**Bombay**](https://github.com/zerovexz/bombay-stealer-casefile), which anyone could build from a website, and [**SilentNet**](https://github.com/zerovexz/silentnet-field-report), which keeps its server address in a smart contract so you can't just take the site down.

[**rat-check**](https://github.com/zerovexz/rat-check) came out of WeedHack. It checks a mod for this kind of thing without running it.

I've also reported sites and servers spreading this stuff. Cloudflare restricted two servers that were collecting stolen data, and Lovable accepted two reports about a fake download site. [Here's what I sent and what they said.](takedowns.md)

### How I work

Claude and ChatGPT do most of the technical work. I decide what gets built, push back a lot, and publish it.
