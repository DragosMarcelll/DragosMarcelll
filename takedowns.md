# Takedown reports, January to March 2026

Fake copies of a Minecraft mod I had worked on were spreading stealers. These
are the reports I can show from my email accounts. Written up with Claude from
those emails. Addresses are defanged; do not visit them.

| Reported | To | What | Result |
|---|---|---|---|
| 26 Jan | Cloudflare `a24370eba22ed588` | Worker receiving stolen data: `4129806[.]synapsedin[.]workers[.]dev` | Access restricted |
| 29 Jan | Cloudflare `b5a9f725f2001df0` | Worker receiving stolen data: `kxuqiwra[.]edinmclol[.]workers[.]dev` | Access restricted |
| 29 Jan | Cloudflare `0083015d3f7f2870` | Second report on the same Worker | Access restricted |
| by 30 Jan | Cloudflare `f03e5e6b3b8ecf58` | Third report on the same Worker, from my other address | Access restricted |
| 26 Jan | Netcraft `NC-609751` | Fake download site serving malware | They could not confirm it. I sent screenshots of the code; on 1 Feb they replied the site was down |
| 20 Feb | Cloudflare `ac5addcccc244a86` | Another fake site | Content already gone when checked |
| 1 Mar | Cloudflare `904c7e28d22d54af` | A third Worker | Rejected: not enough detail |

I also sent reports to Lovable and GoDaddy. I have no confirmed result from
either.

## Cloudflare's replies

Screenshots of the replies, cropped and enlarged. Two of them
(`0083015d3f7f2870` and `f03e5e6b3b8ecf58`) stop before the last field, which
names the mod. I can forward the original emails.

### `a24370eba22ed588` (26 January 2026)

![Cloudflare reply to report a24370eba22ed588: access to the reported URL restricted](assets/takedowns/a24370eba22ed588.png)

### `b5a9f725f2001df0` (30 January 2026)

![Cloudflare reply to report b5a9f725f2001df0: access to the reported URL restricted](assets/takedowns/b5a9f725f2001df0.png)

### `0083015d3f7f2870` (30 January 2026)

![Cloudflare reply to report 0083015d3f7f2870: access to the reported URL restricted](assets/takedowns/0083015d3f7f2870.png)

### `f03e5e6b3b8ecf58` (30 January 2026)

![Cloudflare reply to report f03e5e6b3b8ecf58: access to the reported URL restricted](assets/takedowns/f03e5e6b3b8ecf58.png)

## What I learned

- Evidence matters. Cloudflare rejected the report that lacked detail, and
  Netcraft could not confirm my first one.
- One takedown does not end it. The fake copies kept coming back on new
  addresses.
