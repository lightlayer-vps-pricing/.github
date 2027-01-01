Lightlayer's Light Cloud VPS starts at **$4.00/month** for 1 core, 1 GB RAM, one IPv4 and a 100 Mbps port with unmetered traffic. The next step up is $5.60/month for 2 cores, 2 GB RAM and a 200 Mbps port, and the top plan is $53.60/month for 32 cores and 32 GB RAM. All three bill monthly, none includes a free trial, and there is **no refund window**. Most people should buy the $5.60 Pay As You Go plan because it is the only cheap tier that can be upgraded; the $4.00 Startup plan is a fixed-size box that suits one light job and nothing more.

> **Fast pick:** Startup at $4.00 for a single blog, static site, monitoring node or jump box. Pay As You Go at $5.60 if you may want more cores, RAM, IPs or port speed later. Business at $53.60 only if you actually need 32 cores on one IPv4. 👉 [Open Lightlayer's client area and pick your plan and location](https://account.lightlayer.net/?affid=690)

<img width="3056" height="1440" alt="image" src="https://github.com/user-attachments/assets/25397d22-b68e-45f4-9a1b-898d62b6c738" />

## All current Light Cloud plans

Prices are in USD and billed monthly, as listed on Lightlayer's official Light Cloud pricing page (read 19 November 2026, cross-checked in the store on 3 December 2026). Disk size is not stated on the price card for any of the three, so confirm it in the cart.

| Plan | Configuration | Port and traffic | Price | Billing | Order |
| --- | --- | --- | --- | --- | --- |
| Light Cloud Startup | 1 core, 1 GB RAM, 1 IPv4, **not upgradeable** | 100 Mbps, unmetered | $4.00/mo | Monthly | [ Open the plan list](https://account.lightlayer.net/?affid=690) |
| Light Cloud Pay As You Go | From 2 cores, 2 GB RAM, 1 IPv4, upgradeable | From 200 Mbps, unmetered | $5.60/mo starting | Monthly | [ Open the plan list](https://account.lightlayer.net/?affid=690) |
| Light Cloud Business | 32 cores, 32 GB RAM, 1 IPv4, upgradeable | 200 Mbps, unmetered | $53.60/mo | Monthly | [ Open the plan list](https://account.lightlayer.net/?affid=690) |

Storage, virtualization and SLA fields are absent from that page. A November 2026 plan tracker reading the same store also recorded disk as "not stated", and the Terms of Service name Windows 2003 and 2008 as available images, with activation left to you and no licence included in the price.

## What the first payment and the first year actually cost

There is no trial, no hourly billing and no money-back period, so a one-week test costs exactly what a month costs: $4.00 on Startup, $5.60 on Pay As You Go, $53.60 on Business. Paying month by month, the first year runs **$48.00**, $67.20 and $643 respectively. Paying a year up front is not how these three are sold; annual billing exists on a separate set of port-tier plans described below.

Cancelling does not return cash. The terms state that account balances can be used for purchases of all Lightlayer products but cannot be withdrawn, and refunds are limited to faults on Lightlayer's side. Delays, packet loss and outages caused by data centres or network operators are explicitly not compensated, and no uptime SLA is published. If you may want your money back after a bad week, this brand is the wrong place to spend it. 👉 [Check the current plan prices in Lightlayer's cart](https://account.lightlayer.net/?affid=690) before you commit to a month.

## The disk size is the one spec the price card leaves out

The $4.00, $5.60 and $53.60 cards list cores, RAM, IPv4 count, port speed, traffic and upgradeability, but no disk. Where disk does show up is on the annual line: $24.99/year buys 1 vCPU, 1 GB RAM and 50 GB, a configuration confirmed by a June 2026 review of the brand. A reviewer who read the store on 27 September 2026 counted thirteen variants of that same box, all at $24.99/year, differing only in network class and port speed, from a Premium 20 Mbps unmetered port to a Global 200 Mbps port with 1 TB, plus two 1 Gbps variants at $41.99 and $83.99/year.

The annual price is a port tier, not a hardware tier. A 20 Mbps Premium port and a 200 Mbps Global port sit on the same 1 vCPU / 1 GB / 50 GB machine at the same yearly price. Premimum adds CN2 and CMIN2 routes on top of mainland BGP; Standard adds mainland BGP; Global is plain international transit.

For the San Jose optimised line, a review dated 22 December 2026 documented SJ-VP04-L at 1 core / 1 GB / 50 GB SSD / 1 Gbps / 1 TB for a **$9.90/month** list price, with the cheaper SJ-VP04-LITE (50 GB HDD, 300 Mbps, 500 GB) out of stock on 21 December 2026. A September 2026 news post in the client area advertised SJ-Lite Cloud at $2.45/month, half of $4.90, which shows how far promo pricing can fall below list and how fast that stock disappears.

## Which location and network class to choose

Pick the location by your visitors, then the network class by how much you care about mainland China peak hours.

| Network class | What it adds | Who it fits |
| --- | --- | --- |
| Premium | CN2 and CMIN2 return routes on top of mainland BGP | Mainland-facing sites, APIs, game traffic, anything that must hold up at 8–11 pm |
| Standard | Mainland BGP, larger ports | Development boxes, downloads, mid-budget projects |
| Global | International transit only | Overseas audiences, scraping, TikTok US-facing work; not a mainland direct-connect line |

Third-party tracking lists eight locations in six countries, including Los Angeles, San Jose, Ashburn, Hong Kong, Singapore, Tokyo, London and Frankfurt, with Taiwan and Manila appearing on the store at various points. Hong Kong is the low-latency choice for southern China; Los Angeles and San Jose are the value choices for cross-Pacific traffic.

What the network actually delivers was measured on 22 December 2026 on the San Jose optimised plan, in both a morning and an evening run. China Telecom went over 59.43 CN2 GIA at 126–130 ms from Shanghai with zero packet loss in both windows. China Mobile went over AS58807 CMIN2 at 142–143 ms, also zero loss. China Unicom was the failure: 205–229 ms during the day on AS10099 and AS4837, then switched to TATA AS6453 at peak and jumped to **308–401 ms**. International iperf3 from the same box was 751/782 Mbps to Los Angeles, 766/641 Mbps to New York and 652/579 Mbps to Singapore.

## Who should not buy a Lightlayer VPS

Skip it if any of these describes you:

- **You are on China Unicom and care about evening speed.** The measured evening reroute to TATA took the San Jose box to 308–401 ms, while Telecom and Mobile stayed flat.
- **You need Claude or Google search from the IP.** On that same San Jose IP range, Cloudflare's bot score read 95/100 by day and 97/100 at peak, Claude returned HTTP 403 in both windows and Google redirected to its /sorry check. ChatGPT, Gemini and YouTube opened normally.
- **You run a write-heavy database.** The 50 GB SSD was throttled to 7.3 MB/s mixed 4K, about 1.8k IOPS, with sequential reads in the 208–415 MB/s range. Static sites, reverse proxies, containers and probes are fine; a busy WordPress with plugins, or MySQL, is not.
- **You need TikTok US, Disney+ or an accurate US geolocation.** The 154.83.*.* range is registered in the Seychelles and broadcast from San Jose, so several geo databases place it in Seychelles, and an IP reputation checker scored the browser environment 67/100.
- **You need native IPv6 or outbound port 25.** The tested plan was IPv4-only with 25 blocked, and the brand's mail policy is opt-in email with spam banned.
- **You want a refund, a trial or a written uptime guarantee.** None of the three exists.

## Limits that only appear in the terms of service

The abuse schedule is the part buyers discover after the fact. A first abuse complaint suspends the server and carries a **$20 per IP** penalty; a second suspension comes with no refund, and three complaints mean termination. Infringement complaints run $50 per IP. You get six hours to respond and 24 hours to fix, after which the server can be pulled without refund. An IP blocked because of your own business activity is not replaced, and Lightlayer reserves the right to reclaim resources including IP, bandwidth and server hardware. Reinstalls are free once per server per month, then 30 yuan each. Backups are not included. 👉 [Read the plan list and terms from Lightlayer's client area](https://account.lightlayer.net/?affid=690) with these numbers in mind.

## Support, payment and the first-login trap

Support runs on tickets, email and a Telegram channel, with 24/7/365 response time claimed on the About page. A June 2026 review reported replies inside a few hours, in English only, with no Chinese-language channel; a service tracker grading the brand gave support a C. Payment methods are not published on the site. The same June review reports Alipay, PayPal and credit cards at checkout, which is worth confirming before you build a workflow around it.

One operational detail that catches new users: after provisioning, the firewall blocks all ports by default and you open the ones you need in the panel. If SSH or HTTP is unreachable on a fresh box, that is usually why.

## How Lightlayer compares

Four providers come up as alternatives, and each gives you something Lightlayer does not.

| Provider | Verified terms | Where it wins |
| --- | --- | --- |
| DMIT | 99% SLA with a named compensation table, 3-day and 30-day refund tiers, from $10.90/mo | You want a refund path and written compensation |
| RackNerd | $35.99/year for 2 GB RAM and 5 TB, no routing promises | You want cheap capacity and do not need China-optimised routes |
| ZgoCloud | Cheaper China-optimised routes, written 3-day refund, AUP bans proxies | You want optimised routing with a short refund window and do not need proxies |
| HostDare | One-way GIA, positioned for home broadband use | You want GIA inbound on a small budget |

Lightlayer's edge is the $4.00 entry price with a dedicated IPv4 and unmetered traffic, plus the annual $24.99 port tiers. Its weakness is the absence of refunds, SLAs and published disk specs.

## Before you pay, and the final rule

Check three things in the cart: the disk size on the plan you selected, the renewal price if you are buying any promo (the San Jose promo sample renewed at $4.90 rather than the $9.90 list, and November 2026 dedicated-server promos stated same price on renewal, but cloud promos vary), and whether a coupon is live. Promo codes are posted in the client-area news and the Telegram channel; no code was confirmed active on 31 December 2026, so treat any you find in older roundups as expired until the cart accepts it.

The rule: one light box on a tight budget takes Startup at $4.00. Anything you might grow, or anything wanting more than a 100 Mbps port, takes Pay As You Go at $5.60 for the upgrade path and 2 GB RAM. Business at $53.60 is for people who already know they need 32 cores, and almost nobody reading this does. If you are on Unicom at peak, or you need Claude, TikTok US or a fast database disk, take your money elsewhere. 👉 [Go to Lightlayer's store, choose your location and order](https://account.lightlayer.net/?affid=690).
