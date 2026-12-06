# Vast.ai minimum deposit: $5 to start, how many GPU hours that buys, and the charges that keep running after you press Stop (plans, hidden costs, and cheaper alternatives to a 4090 test)

The minimum deposit on Vast.ai is **$5**. That figure comes from the platform's own quickstart documentation ("The minimum deposit amount on Vast.ai is $5"), and it holds whether you top up by card through Stripe or in crypto through BitPay or Crypto.com. Five dollars buys roughly 14 hours on the cheapest on-demand RTX 4090 listed at the start of December, or about 10 and a half hours at the typical 4090 rate of $0.47/hr. Those numbers cover the GPU only. Storage and bandwidth are billed separately, and storage keeps billing after you stop the machine.

Below: what $5 converts into across the card range, the four rental options and which one a first test should skip, the two charges that survive a Stop, what happens at a zero balance, and how $5 compares with what Runpod, Lambda and SaladCloud ask for at sign-up.

> **Most first rentals:** add the $5 minimum, rent one on-demand RTX 4090, run the test, then **Delete** the instance rather than stopping it.
> 👉 [Open the Vast.ai console and add the $5 minimum](https://cloud.vast.ai/?ref_id=893641)

## What the $5 actually buys

Vast quotes prices per hour but bills the GPU per second while the instance runs, so a 40-minute ComfyUI session costs 40 minutes, not a rounded hour. Your balance updates every few seconds.

The table below uses the lowest on-demand and lowest interruptible rates among verified machines on 3 December. These are "from" prices, not averages.

| GPU | On-demand from | GPU hours for $5 | Interruptible from | GPU hours for $5 |
| --- | --- | --- | --- | --- |
| RTX 3060 | $0.053/hr | ~94 | $0.040/hr | ~125 |
| RTX 4060 Ti | $0.077/hr | ~65 | $0.040/hr | ~125 |
| RTX 3090 | $0.147/hr | ~34 | $0.092/hr | ~54 |
| RTX 4090 | $0.347/hr | ~14 | $0.087/hr | ~57 |
| RTX 5090 | $0.427/hr | ~12 | $0.236/hr | ~21 |
| RTX PRO 6000 S | $1.333/hr | ~3.7 | $0.467/hr | ~10.7 |

The cheapest offer is not the typical one. A late-November read of 190 live 4090 offers put the median on-demand rate at $0.47/hr, with the floor at $0.28. At the median, $5 covers about 10.6 hours of 4090 time. A 30-day month of four-hour daily sessions at that median runs about $56 in GPU time alone.

Two practical notes on the arithmetic. First, the cheapest machines are often unverified new hosts, which Vast hides by default; the "from" column assumes you have unchecked that filter. Second, none of these figures include the disk you rent alongside the GPU, which is where small budgets actually leak.

## Every rental option on Vast.ai, and which one a first test should skip

Vast has no subscription and no monthly plan. You prepay credit, then choose a billing mode per instance. There are three consumer modes plus an enterprise contract.

| Instance type | Billing and price | Can it be interrupted? | Best for | Start here |
| --- | --- | --- | --- | --- |
| On-Demand | Fixed host rate, billed per second while running | No | Anything that cannot restart mid-run | [Search on-demand machines](https://cloud.vast.ai/create/?ref_id=893641) |
| Interruptible | You set a bid, often 50%+ below on-demand | Yes, when outbid or rented on demand | Batch jobs that write checkpoints | [Bid on interruptible capacity](https://cloud.vast.ai/create/?ref_id=893641) |
| Reserved (1, 3 or 6 months) | Rent on demand first, then prepay from the instance card; discount grows with term, up to 50% | No | The same machine for weeks or months | [Rent, then prepay from the instance card](https://cloud.vast.ai/create/?ref_id=893641) |
| Enterprise | Custom pricing, not published | No | Teams needing single-tenant isolation, a private network, SOC 2 and 24/7 support | [Open an account to request a quote](https://cloud.vast.ai/?ref_id=893641) |

For a $5 test, skip Reserved. The prepaid credit is locked to that one instance and cannot move to another host, so a host that dies or raises its storage rate leaves your money stranded on a machine you no longer want. Cancelling early also claws back the discount you have already used plus a 5% fee, and topping up mid-term recalculates the discount in a way that can make it worse. Reserved makes sense once you have run a specific host for a week and know it is stable, not before.

Interruptible is the better cheap option for a first experiment, with one condition: your job must survive a restart. A bid gets you the machine only while nobody bids higher, and a higher bid kills the running process. For a ComfyUI render or a short fine-tune that saves checkpoints, that is a 60–75% discount for a risk you can absorb. For anything that runs for hours without saving state, pay the on-demand rate.

There are more than 90 GPU models across 40-plus data centers, from an RTX 3060 up to a B200, and each host sets its own rate for the same card. Two 4090s can differ by 4x in price on the same screen.

## GPU, storage and bandwidth are billed at the same time

Vast bills three things separately, and all three rates are set by the host. Hovering over a price on the search page shows the breakdown before you rent.

**GPU: only while running.** Per second, as above.

**Storage: for as long as the instance exists.** This is the line most people miss. Stopping an instance detaches it from the GPU and stops compute charges, but the disk stays allocated on the host's machine and keeps billing. The docs are explicit: "You are still charged storage costs for stopped instances." Only Delete stops all charges. A stopped 4090 you forgot about will drain $5 over a few days of doing nothing.

Disk size is also fixed when you create the instance and cannot be expanded later. If you underestimate, you create a new instance with a bigger disk and start over. Allocate more than you think you need, especially for model weights.

**Bandwidth: per byte in and out.** Rates vary enormously between hosts. In a mid-November read of 347 live 3090, 4090 and 5090 offers, the median download price was $3.91/TB and the median upload $4.04/TB, but one offer in ten charged $39.06/TB or more, and the highest was $52.08/TB. At $40/TB, pulling 100 GB of video models costs $4 before you render a single frame, which is most of your deposit. Check the "Internet" line in the price tooltip before you rent anything that downloads big files.

## What happens when the $5 runs out

At a zero balance, running instances are stopped automatically. What happens next depends on whether a card is on file.

With a saved card, Vast charges it periodically to cover the negative balance and your instances survive with their data intact. Vast also allows a short grace period before deletion, sized according to your account's average daily spend, so older accounts get a longer buffer. Without a card, there is no backup payment method, and the instances and their stored data are eventually destroyed.

Autobilling is the setting that prevents all of this, and it only works with a credit card (not crypto). Two thresholds are worth setting together: an auto-charge threshold slightly above your average daily spend, and a low-balance email alert a little below it. If the automatic charge fails because a card expired, the email is your only warning before the disk disappears.

> 👉 [Add credit and set your autobilling threshold](https://cloud.vast.ai/?ref_id=893641) before you rent, not after.

## Five things to settle before you click Rent

**Verify your email first.** An unverified account cannot rent a machine, create a team, or add credit. The verification mail can be resent from Settings if it lands in spam.

**Decide how you will connect.** SSH needs a key pair with the public key uploaded to the Keys page. Jupyter needs the provided TLS certificate installed; without it, Windows and Linux show a certificate warning you can click through, and macOS blocks the connection outright.

**Expect the first start to be slow.** Cached images launch quickly, but a fresh pull takes 10 to 60 minutes. Pick a popular template (PyTorch, ComfyUI, TensorFlow) if you want to skip that wait on your first run.

**Filter for reliability.** Every machine starts with a 60% reliability score based on historical uptime. For anything running longer than an hour, filter to 99% or better; a host that drops mid-job costs more than the discount was worth.

**Know what the Secure Cloud filter costs you.** It restricts results to vetted data centers with ISO 27001 and Tier 3/4 standards, which is the right choice for client data. It also shrinks the pool hard: only 11.8% of those 347 live 3090/4090/5090 offers came from datacenter hosts, so filtering usually raises the price and cuts the selection. Renters are isolated in unprivileged Docker containers either way, so other customers cannot see your data; the variable is the host's physical security.

> 👉 [Search on-demand GPUs and filter by reliability and host type](https://cloud.vast.ai/create/?ref_id=893641)

One more administrative point: nothing in Vast's renter documentation asks for ID or KYC. Identity checks happen on the host payout side, not for people renting GPUs.

## Refunds, trials and promo codes

There is no free trial, and no public promo code. Referral links exist, but they do not change prices, and codes offered on third-party pages typically add nothing to your balance.

Credit you have already spent is not refundable. Unspent credit can be requested back through the website chat, and Vast's documentation describes that as refundable in most cases. If you add $5, run one test, and decide the platform is not for you, ask for the remainder rather than leaving it there.

## How $5 compares with other entry points

Vast's $5 is on the low end, though not uniquely so, and the deposit is not the number that decides your first month.

| Platform | Minimum to start | RTX 4090 rate for reference |
| --- | --- | --- |
| Vast.ai | $5 deposit | $0.47/hr median, from $0.28 |
| Runpod | One hour of credit for the chosen machine; $100 per transaction with a prepaid card | $0.89/hr Secure Cloud, $0.34/hr Community Cloud |
| SaladCloud | Top-ups from $5 | Not a like-for-like 4090 comparison |
| GPUFlow | $10 top-up, no fee | API access rather than a full machine |
| Lambda | $10 card pre-authorization, refunded | Major credit cards only, supported countries only |

On raw GPU price, a median Vast 4090 at $0.47/hr is roughly half Runpod's $0.89/hr Secure Cloud rate. Runpod's Community Cloud tier at $0.34/hr is competitive on paper, and managed platforms charge more because they absorb the host-selection work. AWS and Google Cloud are a different category entirely: new accounts start with a GPU quota of zero and have to request an increase before renting anything.

## Which option fits you

**Testing once, to see if a model runs:** $5, one on-demand RTX 4090, a popular template, delete when finished. Budget the deposit as a test cost, not as compute you must consume.

**A few days of batch work:** interruptible on the cheapest verified card that fits your VRAM, with checkpointing built into the script. $5 goes a long way here; a 3060 at $0.04/hr interruptible is over 100 hours.

**Weeks on the same machine:** run it on demand for a week first, confirm the host's uptime and bandwidth rate, then prepay Reserved. Accept that the credit is tied to that instance.

**Client data or production traffic:** Secure Cloud filter, reliability 99%+, and expect to pay more and choose from less. If that is your whole workload, a managed provider may be less work than filtering a marketplace.

Two things to confirm on the offer card before you pay: the bandwidth price per TB, and the disk size you are allocating (it cannot be changed later). Those two decide whether your $5 lasts 14 hours or disappears in an afternoon of downloads.

👉 [Sign up, add $5, and put it on a single on-demand card](https://cloud.vast.ai/?ref_id=893641)
