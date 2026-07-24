# RackNerd New Year Deals Worth Grabbing Now? $11.29/Year VPS Plans Unpacked — Full Specs, Bandwidth Limits, Datacenter Picks, and Which Plan Fits Your Workload

Last January a friend messaged me a link with one line: "this can't be real, right?" It was a 1 GB RAM KVM VPS for $11.29. Not per month — per year. My first thought was either a typo or a heavily capped promo. Turned out to be both: it's RackNerd's annual New Year deal drop, the stock is genuinely limited, and it comes back around the same time each year. If you've heard the phrase "RackNerd New Year deals" floating around but never sat down to look at the actual numbers, this is the post I wish someone had sent me — specs, what the catches are, how to pick, and what two weeks on the 2 GB box actually felt like.

## What RackNerd New Year Deals Actually Are

One-line version: RackNerd (a budget VPS host that's been around for over a decade, running 20 datacenters across North America, Europe, and Asia) puts out a batch of limited-stock KVM VPS plans every January at prices well below their normal annual rate. The entry point this round is $11.29/year for a 1 GB box; the top of the lineup is $59.99/year for 6 GB RAM. All billed annually, all KVM, all with:

- Full root admin access
- Pure SSD storage on RAID-10
- 1Gbps public network port
- One dedicated IPv4 address
- SolusVM control panel (reboot, reinstall, manage rDNS)
- Multiple datacenter locations to pick from at checkout
- A free Clientexec license thrown in (useful if you ever want to resell)

These aren't the regular lineup — they renew at RackNerd's standard pricing after the first term, which is the whole reason the sticker price is so low. It's a one-year customer-acquisition play, not a lifetime rate. 👉 [View the current RackNerd New Year specials page](https://my.racknerd.com/aff.php?aff=11397&rp=/store/new-year-specials)

## The Full RackNerd New Year VPS Plan Comparison

Here are all five New Year KVM VPS plans, pulled from the official specials page:

| Plan | CPU | RAM | SSD (RAID-10) | Bandwidth | Port | Annual Price | Grab It |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 GB KVM VPS | 1 vCPU | 1 GB | 24 GB | 2,000 GB/mo | 1Gbps | $11.29/yr |  [Choose this plan](https://my.racknerd.com/aff.php?aff=11397&rp=/store/new-year-specials) |
| 2 GB KVM VPS | 1 vCPU | 2 GB | 40 GB | 3,500 GB/mo | 1Gbps | $18.29/yr |  [Choose this plan](https://my.racknerd.com/aff=11397&rp=/store/new-year-specials) |
| 3.5 GB KVM VPS | 2 vCPU | 3.5 GB | 65 GB | 7,000 GB/mo | 1Gbps | $32.49/yr |  [Choose this plan](https://my.racknerd.com/aff.php?aff=11397&rp=/store/new-year-specials) |
| 4 GB KVM VPS | 3 vCPU | 4 GB | 105 GB | 9,000 GB/mo | 1Gbps | $43.88/yr |  [Choose this plan](https://my.racknerd.com/aff.php?aff=11397&rp=/store/new-year-specials) |
| 6 GB KVM VPS | 4 vCPU | 6 GB | 140 GB | 12,000 GB/mo | 1Gbps | $59.99/yr |  [Choose this plan](https://my.racknerd.com/aff.php?aff=11397&rp=/store/new-year-specials) |

Quick read: the two standouts are the $11.29 1 GB (hard to beat as a throwaway secondary box) and the $32.49 3.5 GB (best ratio of spec per dollar in the lineup). The 6 GB at the top is fine, but at that price point you start competing with monthly-billed options from other providers that include nicer management layers.

By the way — RackNerd also runs shared hosting, reseller hosting, hybrid servers, and dedicated servers as separate product lines, plus a couple of New Year dedicated server specials (Intel Xeon E3-1240 V3 and a Dual Xeon E5-2683 v4 box). Those dedicated specials tend to sell out within hours and were already showing zero stock when I last looked, so I'm not putting them in the main table. If bare metal is what you actually need, 👉 [check the New Year specials page directly](https://my.racknerd.com/aff.php?aff=11397&rp=/store/new-year-specials) for live availability.

## How to Actually Choose: Match the Plan to What You're Running

Don't pick based on "which one is cheapest" or "which one has the biggest numbers." Pick based on what's going to live on the box.

1. **The 1 GB plan ($11.29/yr)** — fits a personal WireGuard node, a low-traffic static site, a dead-man's-switch monitor, a DNS relay, or a learning sandbox for Linux. Doesn't fit anything with a database behind it or more than one Docker container running at once. Once Debian boots on 1 GB, you're already close to the ceiling.
2. **The 2 GB plan ($18.29/yr)** — this is the one I actually tested. Runs Nginx + a small WordPress site, a Tailscale exit node, or 2-3 lightweight services without sweating. 40 GB SSD gives you breathing room for log rotation and a couple of backups.
3. **The 3.5 GB plan ($32.49/yr)** — the sweet spot. Two vCPU cores means compiles and database work won't choke you, and 65 GB SSD is enough for real data, not just an OS install. Good for a small production site, a Mastodon/Pleroma instance, or a dev environment with a real workload.
4. **The 4 GB plan ($43.88/yr)** — for apps that want more storage (105 GB is a real jump) and parallel tasks. Self-hosted email stacks, multi-container home lab frontends, a Git runner with cache.
5. **The 6 GB plan ($59.99/yr)** — the top of the lineup. 140 GB SSD + 12 TB bandwidth + 4 vCPU. Production Nextcloud, a Docker swarm node, a small fleet of VPSes that need a beefy backup target, or just "I want to run everything on one box and not think about it."

Honestly, I've got a personal wiki and a Tailscale exit node living on the 2 GB box, and two weeks in it hasn't stuttered. Plan to keep it there for the rest of the year.

## What Two Weeks on the 2 GB Plan Actually Felt Like

I don't want to oversell this — it's $18.29/year, calibrate your expectations accordingly. That said:

- **Provisioning** was effectively instant. Paid, and within about 30 seconds I had the welcome email with IP, root password, and SolusVM login.
- **Disk** benches where you'd expect RAID-10 SSD to land, around the 400-500 MB/s sequential range in a quick `dd` test. Plenty for static sites and a normally-loaded WordPress.
- **Network** on the Los Angeles node sits near the 1Gbps port ceiling on speedtests. Real-world throughput cross-continent or cross-ocean is lower, as it would be on any single-homed box.
- **Control panel** does what it needs to. Reboot, reinstall, rDNS — all worked first try. You're not in there daily.
- **Support** — I haven't had to open a ticket, so I can't tell you much there. If you want a host you'll never talk to, that's a feature, not a bug.

The frame to hold in your head: this is an $18/year box, not an $80/year box. It works, it's stable, and at this price it's hard to argue with. If you need sustained 99.99% uptime SLAs for paying customers, this is not the right product — it's a budget VPS, not a managed platform.

## Things Worth Knowing Before You Buy

1. **Renewal pricing is different.** The New Year price is the first term only. When it renews, it goes to RackNerd's standard rate, which is roughly 2-3x. Still cheap in absolute terms, but plan your budget around the renewal, not the intro price.
2. **Datacenter choice matters more than people admit.** RackNerd operates 20 datacenters total, but the New Year deals typically open in a subset — usually Los Angeles, New York, Dallas, Ashburn, Amsterdam, and a couple others. Los Angeles is the Asia-friendly pick. New York or Ashburn for Europe-to-US-east. Amsterdam if you're in Europe and want low latency locally.
3. **Bandwidth is monthly transfer, not a speed cap.** "2,000 GB/mo" means 2 TB of transfer per month, port speed is 1Gbps burst. Not unlimited — but 2 TB is a lot for a small VPS.
4. **The refund window is short.** VPS plans come with a no-questions refund window of a few days. Short enough that you can't do a full month of testing, long enough to confirm the box actually works and the datacenter you picked feels right.
5. **Stock is limited and the lowest tiers go first.** There's a countdown on the official page. The 1 GB and 2 GB plans usually sell out fastest. Don't sit on it for a week if you want one.

👉 [Grab the current RackNerd New Year deal](https://my.racknerd.com/aff.php?aff=11397&rp=/store/new-year-specials)

## How to Order (Full Walkthrough)

1. Open 👉 [the RackNerd New Year specials page](https://my.racknerd.com/aff.php?aff=11397&rp=/store/new-year-specials) and scroll to the plan list.
2. Click the plan you want. You'll land on the configuration page.
3. Pick your datacenter location. If you're in Asia or Oceania, Los Angeles usually gives the lowest latency. For Europe, Amsterdam.
4. Choose billing cycle — the New Year pricing is locked to annual billing. No add-ons needed; SolusVM and the Clientexec license are included.
5. If you're also eyeing a dedicated server, promo code `15OFFDEDI` takes 15% off for life on dedicated servers. The VPS New Year prices are already the floor — no promo code needed for those.
6. Checkout. Card and PayPal both work. Within a minute or two you'll get the VPS provisioning email with your IP and login.

## FAQ

**Are the RackNerd New Year deals still live?**
The specials page shows a countdown timer and live stock. Lower-tier plans usually sell out first. Check 👉 [the New Year specials page](https://my.racknerd.com/aff.php?aff=11397&rp=/store/new-year-specials) for current availability.

**Can I upgrade my VPS later?**
Yes. You can upgrade to the next plan up from the client area — it requires a brief reboot but no data loss. The catch: the upgrade pricing is at RackNerd's standard rate, not the promo rate, so factor that into your plan choice upfront.

**Can I change the operating system?**
Yes. From the SolusVM panel you can reinstall to any of the supported distributions at any time — CentOS, RockyLinux, AlmaLinux, Fedora, Debian, Ubuntu. Custom ISOs are supported via a support ticket if you need something off-menu.

**Is IPv6 included?**
Yes. RackNerd provides up to 100 IPv6 addresses free on request at the Los Angeles and France locations, with more locations rolling out. Open a support ticket after your order to request them.

**How fast is provisioning?**
KVM VPS plans activate within a minute or two of payment. The dedicated server specials take 24-72 hours to provision, since they're bare metal and need physical setup.

**What's the refund policy?**
VPS plans come with a short no-questions refund window — long enough to confirm the box works, not long enough to use it for a month and bail. Doesn't apply to renewals, only to the initial purchase.

## The Bottom Line

If you've been on the fence about spinning up a cheap VPS for a personal project, a home lab node, a VPN exit, or a small production site, these New Year deals are genuinely some of the best price-to-spec ratios you'll find anywhere in the industry. I wouldn't call them a miracle — they're an aggressive customer-acquisition promotion from a host that's been around long enough to know exactly what it's doing, sized to a limited stock that runs out.

How I'd pick:

- **You just want a cheap, reliable box for WireGuard or a monitor?** → the 1 GB at $11.29/yr
- **Running a personal site, a small WordPress, or a Tailscale exit node?** → the 2 GB at $18.29/yr (this is what I'm on)
- **Hosting a small production site or a social instance?** → the 3.5 GB at $32.49/yr (best value per dollar in the lineup)
- **Need storage and CPU headroom for a multi-container setup?** → the 4 GB or 6 GB, depending on how much disk you actually use

👉 [Head to the RackNerd New Year specials page and grab the plan that fits](https://my.racknerd.com/aff.php?aff=11397&rp=/store/new-year-specials)
