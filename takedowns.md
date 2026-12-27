# Takedowns

January to March 2026. Fake download sites for Krypton, a Minecraft cheat client, were
handing out stealers. I reported the sites and the servers receiving the stolen data.
These are the reports I can still show from my emails. Claude helped me write this page.

The addresses are broken on purpose. Don't visit them.

| Reported | To | What | Result |
|---|---|---|---|
| 26 Jan | Cloudflare `a24370eba22ed588` | Worker receiving stolen data: `4129806[.]synapsedin[.]workers[.]dev` | Access restricted |
| 29 Jan | Cloudflare `b5a9f725f2001df0` | Worker receiving stolen data: `kxuqiwra[.]edinmclol[.]workers[.]dev` | Access restricted |
| 29 Jan | Cloudflare `0083015d3f7f2870` | Second report on the same Worker | Access restricted |
| by 30 Jan | Cloudflare `f03e5e6b3b8ecf58` | Third report on the same Worker, from my other email | Access restricted |
| 29 Jan | Lovable | Fake download site they were hosting: `krypton-client[.]com` | Accepted after I sent proof. The site went down on 30 Jan |
| 30 Jan | Lovable | The same site, back up a few hours later | Accepted. On 2 Feb they offered to take it down immediately, no new proof needed |
| 26 Jan | Netcraft `NC-609751` | The same site | They could not confirm it. I sent screenshots of the code; on 1 Feb they replied the site was down |
| 20 Feb | Cloudflare `ac5addcccc244a86` | Another fake site | Content already gone when checked |
| 1 Mar | Cloudflare `904c7e28d22d54af` | A third Worker | Rejected: not enough detail |

I sent Lovable two more sites later, but they weren't hosting those. I also reported to
GoDaddy, who confirmed they got it but never told me the result.

## What Cloudflare said

The full emails, zoomed in. I can forward the originals.

### `a24370eba22ed588` (26 January 2026)

![Cloudflare reply to report a24370eba22ed588: access to the reported URL restricted](assets/takedowns/a24370eba22ed588.png)

### `b5a9f725f2001df0` (30 January 2026)

![Cloudflare reply to report b5a9f725f2001df0: access to the reported URL restricted](assets/takedowns/b5a9f725f2001df0.png)

### `0083015d3f7f2870` (30 January 2026)

![Cloudflare reply to report 0083015d3f7f2870: access to the reported URL restricted](assets/takedowns/0083015d3f7f2870.png)

### `f03e5e6b3b8ecf58` (30 January 2026)

![Cloudflare reply to report f03e5e6b3b8ecf58: access to the reported URL restricted](assets/takedowns/f03e5e6b3b8ecf58.png)

## What I learned

- Send proof. Cloudflare rejected the report that had too little detail, and Lovable and
  Netcraft both asked for evidence first.
- They come back. One server goes down and the same thing shows up on a new address.
