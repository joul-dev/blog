---
title: "15,000 ad views, $0.77: the economics of a free AI image generator"
date: 2026-12-18
description: "A stranger's post sent 3,780 visitors to my free image generator in a day. The ads paid 77 cents. What actually paid off was something else."
tags: ["siestart", "gen-image", "runqy", "indie-dev", "ads"]
draft: false
cover:
  image: "free-sample-stand.webp"
  alt: "A small white and orange robot handing out free picture cards to a queue of paper figures, next to an almost empty tip jar with one coin"
---

On December 14, someone I've never met put my side project in a list on X called "5 uncensored AI sites that feel illegal". It sat at number five, right after much bigger names. The post got 286 likes and 49 reposts.

The next day, [Siestart](https://siestart.com) had 3,780 visitors. A week earlier it had 3.

I had always told myself that a free AI image generator could pay for itself with ads. This was the week I got to check.

## What Siestart is

Siestart is a free image generator. No account, no credits, no card. You type a prompt, you wait your turn in a queue, you get your image.

The reason it can be free is boring. [gen-image](https://gen-image.com) and [imference](https://imference.com) run on GPUs I rent on Vast.ai and RunPod, through [runqy](https://github.com/Publikey/runqy), our open-source task queue. Paying traffic has peaks. Between the peaks, those machines sit idle, and I pay for them anyway. Siestart's jobs go into low-priority queues that only run on that idle capacity. When paying users need the GPU, Siestart waits.

So the marginal compute cost of a Siestart image is, as far as I can tell, zero. That's the "you just wait your turn" part. It also means the only question that matters is not "does it cover its GPU bill". It's "is it worth anything at all".

## The spike

Here is what December looked like, in visitors per day:

| Date | Visitors | Page views |
|---|---|---|
| Dec 3 to 6 | 1 to 3 | a handful |
| Dec 8 | 285 | 2,250 |
| Dec 13 | 595 | 5,666 |
| Dec 14 | 1,332 | 7,900 |
| Dec 15 | **3,780** | **17,697** |
| Dec 16 | 2,458 | 13,661 |
| Dec 17 | 950 | 9,617 |

A classic social spike: up in a day, half-life of about two days.

Where people came from, December 1 to 17:

- X: 5,229
- Direct: 3,010
- **ChatGPT: 984**
- Google: 268
- Reddit: 189

The X number is the post. The ChatGPT number is the one that surprised me. Almost a thousand people arrived from a chatbot's answer, without me doing anything to get there. I don't know what people asked it, and I'm not sure anyone can tell me. But "an LLM recommends you" is now a traffic source on its own, and a bigger one than Google for a site this small.

The audience was global in a way gen-image never is: the US first (2,153), then Indonesia (1,131), India (578), Japan (503) and South Korea (349).

And they used it. In 17 days: 15,704 generations sent, 14,443 images delivered. All of it on machines I was already paying for.

## The ad math

Siestart shows ads while you wait. That's the deal on a free site, and visitors seem fine with it.

Over the same period, the ad network served **69,919 impressions**. They got 390 clicks and 1,376 video views.

Total revenue: **$3.46**.

On the best day of the spike, 15,084 impressions paid **$0.77**.

Not per thousand. In total.

The breakdown by format is where it gets interesting:

| Format | Revenue per 1,000 views |
|---|---|
| Video ad while you wait | about $0.71 |
| Banners | $0.01 to $0.06 |

Banners made up most of the impressions and almost none of the money. The video in the waiting card, which is where people actually look, was the only format that paid something you could call a price.

Why so low? I can see three reasons, and none of them is fixable by adding more ad slots:

- **Geography.** Advertisers pay very different prices depending on where the viewer is. A large part of this audience came from countries where a thousand views are worth cents.
- **Ad blockers.** The kind of person who finds a free AI tool through X is the kind of person who runs an ad blocker.
- **Intent.** People come to make an image, not to buy something. They wait, they look at their result, they leave.

I did the obvious math anyway: double the ad slots and you double the revenue. Double of $3.46 is still a sandwich.

## The affiliate experiment

Ad networks pay per view. Affiliate offers pay per sale, which can be a lot more per person, if anyone buys. So part of the slots showed affiliate offers from other AI products instead.

147 clicks. **$0.00** so far.

That's not a verdict yet. These offers need someone to sign up and pay, and a few hundred clicks is a small sample. I've switched the ad slots fully to affiliate offers to give them a fair run. But I'm not counting on it.

## What actually worked

The interesting number in this whole story isn't on any ad dashboard.

Some of Siestart's ad slots don't show ads at all. They show my own products: gen-image, imference's web app, the desktop app, the MCP server. I call them house ads, and they cost me nothing to run.

They got 60 clicks. Those turned into **22 visitors on gen-image and 33 on imference**, and 4 new gen-image accounts in two weeks.

Four accounts sounds tiny. But a single gen-image subscription pays more in a month than the ad network paid for the entire spike. One conversion beats 70,000 ad views.

That changed how I think about Siestart. It's not a small ad business. It's a free sample, and the shelf it sits on is idle GPU time.

## What the spike broke

A sudden 100x in traffic is a free load test, and it found a few things:

- **The link in the post was cut off.** X shortened the URL on display, and some people copied the truncated text. They landed on a page that didn't exist. Siestart now redirects those cut-off links to the right page.
- **My analytics lied to me.** About a quarter of generations looked "refused". Half of those were people pressing Generate on an empty form, which isn't a refusal at all: the site fills in an example prompt for them. It's now tracked separately, and the real refusal rate is half what I thought.
- **The queue held.** 15,000 jobs on idle capacity, with paying users unaffected. That's runqy doing exactly what it was built for, and the part I was most nervous about.

## What I changed

- Banners from the ad network: gone. They paid almost nothing and made the site look cheap.
- The video slot in the waiting card: now a regular ad card.
- House ads: kept, and now the thing I actually measure. Every link carries a campaign tag, so I can follow a Siestart visitor all the way to a gen-image signup or purchase.

## The takeaway

I went in thinking a free AI image generator could fund itself with ads. At this scale, it can't. Not close.

But I had the wrong question. A free generator isn't an ad business. It's a billboard that pays for itself in GPU minutes you were already wasting. The only number that matters is how many people walk through it into something they'd pay for.

That number is small for now. It's also the only one that went up.
