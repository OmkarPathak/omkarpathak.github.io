---
layout: post
title: "A Year of TrackMyRupee: I Built It Because I Couldn't Find It"
date: 2026-12-15
comments: true
description: One year, 1,690+ commits and 14 versions of the same app. The story of building TrackMyRupee in public, the privacy-first finance tracker I couldn't find anywhere else, with screenshots from every stage.
keywords: building in public, indie hacker India, one year of building, TrackMyRupee, privacy first expense tracker, personal finance app India, net worth tracker India, django side project, build in public journey, manual expense tracker, no SMS finance app, open source finance app
image: /public/img/blog-images/tmr-year-cover.png
author: Omkar Pathak
tags: [TrackMyRupee, Building in Public, life]
---

*From a `git init` on 27 December 2025 to 1,690+ commits, 14 faces of the same app, and one stubborn idea I still believe in.*

![TrackMyRupee today, on desktop and phone]({{ "public/img/blog-images/tmr-year-today.png" | relative_url }})


---

The first commit message in the TrackMyRupee repository is "Initial commit".

Very dramatic. No fanfare, no plan, no logo. Just a Django project and a problem that had been annoying me for years.

It's almost a year since that commit. I went back through all of it last week, version by version, and took screenshots of what the app looked like at each stage. I wasn't ready for what I saw. Some of it made me cringe. Some of it made me proud. A lot of it made me remember why I started.

So this is the story of that year. Not a launch post and not a feature list. Just what actually happened, in the order it happened, including the parts I'd normally leave out.

## Who's writing this

I'm Omkar. I'm a software developer in Pune, and I build things in public. This year I set myself a challenge: 12 products in 12 months. TrackMyRupee was at the top of that list, and it's the one I couldn't stop working on.

I'm telling you this so you know where I'm coming from. I'm not a finance expert and I'm not a founder with a team. I'm one developer with a day job, a salary that disappears too fast, and a habit of opening the editor when something annoys me.

## The itch

Like a lot of salaried people, I get paid on the 1st, and by the 20th I can't fully account for where it went.

I've written about that feeling before. It's not panic. It's a quiet kind of dread, the sense of not being able to explain three weeks of your own life.

I did what every developer does first. I opened a spreadsheet. I kept it up for eleven days.

Then I tried the apps. Moneyview wanted to read my SMS. Walnut wanted the same, and then started nudging me toward loans I never asked for. I uninstalled both. Giving an app access to every message on my phone, just so it could tell me I spent Rs. 320 on Swiggy, felt like a terrible trade.

Here's what bothered me most, and it's the thing that actually started this project.

There were two kinds of tools. The first kind were powerful, but they wanted my SMS, my email, my bank login. The second kind were manual and private, but they were basically fancy notepads. A list of expenses and a pie chart.

I could not find a single personal finance app that was both. Something you control by hand, that doesn't touch your bank, and that still behaves like a proper system: accounts, transfers, loans, investments, net worth, all adding up correctly.

I assumed I just hadn't looked hard enough. After a few weeks I accepted the less comfortable truth. It didn't exist.

So I did what developers do when the thing they need doesn't exist. I opened my editor.

## Day one: ugly, but mine

![The first version of FinanceTracker, 28 December 2025]({{ "public/img/blog-images/tmr-year-day-one.png" | relative_url }})

This is what I built in the first two days. It was called **FinanceTracker**. Yes, really. A Bootstrap dashboard, three blue cards, a stacked bar chart and a table of expenses. You uploaded an Excel sheet and it showed you charts.

It's not pretty. I know. But look at what it already had: a total, a top category, a stacked trend by month, and one click away, search and filters by year, month and category. It answered the one question I cared about, which was "where did the money go?"

And it was mine. Nobody was reading my SMS. Nobody had my bank password. It was just my data in my database on my laptop.

I remember how that felt. It was small, but it was the first time my spending had ever looked back at me.

## The first week: I shipped faster than I was comfortable with

I don't think I've ever worked as fast as I did in those first days. The commit log reads like a to-do list being deleted:

- Bulk insertion of expenses
- A categories master, with monthly limits
- Income tracking
- A calendar view
- Recurring transactions
- A service worker, so it worked like an app

By 30 December, only three days in, I had a landing page. Not because the product was ready, but because I wanted a real place to point people to.

![The 30 December landing page: Master Your Money, Build Your Wealth]({{ "public/img/blog-images/tmr-year-landing-day-three.png" | relative_url }})

"Master Your Money. Build Your Wealth."

If you've ever read a fintech landing page, you've read that sentence. I wrote it without thinking, because it's what landing pages say. It's not wrong. It's just not *mine*. Hold on to that thought, because the tagline is going to change a lot.

On 2 January I made the decision that made it feel like a real thing. I renamed it.

**FinanceTracker** became **TrackMyRupee**.

It's a small change on paper. A string replaced across a codebase. But the name did something to me. "Finance Tracker" is a category. "TrackMyRupee" is a point of view. It said who it was for (people who think in rupees) and what it did (it tracks *yours*).

![TrackMyRupee in January: the first rebranded dashboard]({{ "public/img/blog-images/tmr-year-rebrand.png" | relative_url }})

## A demo, because nobody trusts a finance app on the first visit

One of the first things I added, on 9 January, was a demo mode. No signup. You click, and you're inside a fully populated account.

The reasoning was simple. If I walked into a stranger's finance app, I wouldn't type my salary into it on the first visit. Why would anyone type theirs into mine? The least I could do was let people look around without giving me anything.

That decision still shapes how I think about the whole product. Earn trust first. Ask for data later, or never.

## Three decisions I'd make again

Looking back, the features aren't the interesting part of this year. The decisions are. Three of them, early on, ended up defining the product.

**1. No SMS, no bank linking. Ever.**

This isn't a missing feature. It's the product. I wrote about the technical reasons in [Why I Ruled Out Bank Account Linking From Day One](https://omkarpathak.in/2026/09/04/why-i-ruled-out-bank-account-linking/), but the short version is this. The moment an app reads your messages, it stops being yours.

There was also a quieter reason. When you log an expense yourself, you *feel* it. "Swiggy Sunday. Swiggy Monday. Swiggy Tuesday. Okay, that's a pattern." An automated app never lets you have that moment.

**2. Open source.**

I added the contributing guide and the docs on 29 January. If an app holds your entire financial life, you should be able to read every line of it. I wanted the answer to "what are you doing with my data?" to be "go and check."

**3. Hindi and Marathi.**

I added them on 5 February. A lot of Indian money lives in a mix of languages. The conversation about rent happens in Marathi. The conversation about the SIP happens in English. A tool that only speaks one of them is leaving people out.

## Spring: it started to feel like a real product

In March the product changed shape, and I can point to the exact days.

On **1 March** I wrapped the web app in Capacitor, so there could be an Android and iOS version. On **20 March** I built the first net worth card, with a little sparkline underneath. On **26 March** I added something that made me grin every time I used it: you type a sentence, and the app understands it.

```
swiggy dinner 450
```

Category: Food. Amount: 450. Done in two seconds.

That was the moment manual tracking stopped feeling like manual work. The effort that kept me away from spreadsheets for years, typing in a form, picking a category, a date, an account, collapsed into one line.

![March: a financial health score and spending pace]({{ "public/img/blog-images/tmr-year-health-score.png" | relative_url }})

Around then I also noticed something funny. Look at how the landing page headline kept changing:

| Roughly when | What the landing page said |
|---|---|
| Dec 2025 | Master Your Money. Build Your Wealth. |
| Jan 2026 | Know Exactly Where Every Rupee Goes. |
| Feb 2026 | Know Where Every Rupee Goes & Predict Where It Will Be. |
| Mar 2026 | Stop wondering where your salary disappeared. |
| Apr 2026 | Know exactly where your money is going and where it's headed. |
| May 2026 | Your salary has a story. TrackMyRupee tells you the whole thing. |
| Sep 2026 | The Financial Operating System for India. |
| Dec 2026 | Track expenses and net worth. Keep your bank login private. |

I used to think of this as indecision. I don't anymore. Every change was me understanding what I'd actually built. I started with a generic promise, moved to a feeling (the dread of the 20th), then to a story, and eventually to a system. The last line is the one I'm happiest with, because it says the two things I care about in the plainest words I have.

![The landing page headline, from December 2025 to today]({{ "public/img/blog-images/tmr-year-landing-evolution.png" | relative_url }})

## The part where I almost broke it

If I'm being honest, this is the chapter I'd skip, and it's the one most worth writing.

In mid-May I added loans. And around the same time I started the biggest change in the whole project: moving from a simple balance field to a real double-entry ledger.

Here's the problem. A tool that tracks expenses can get away with a number that goes up and down. A tool that wants to be a *powerhouse*, one that tells you your net worth and means it, can't. It has to be able to prove its own numbers. Every rupee has to come from somewhere and go somewhere, and everything has to add up.

I still have the database backup from that week. It's named `pre_ledger_cutover`. Nobody names a file like that when they're relaxed.

I wrote about what went wrong in a few posts, if you like the technical side:

- [The Missing Primitive: Why Expenses and Income Weren't Enough](https://omkarpathak.in/2026/09/11/the-missing-primitive-transfers/)
- [Accounts, Not Transactions](https://omkarpathak.in/2026/09/17/accounts-not-transactions/)
- [The Day My Balance Field Started Lying to Me](https://omkarpathak.in/2026/09/24/the-day-my-balance-field-started-lying-to-me.md/)

The lesson I took from it is this. I'd originally thought of the ledger as "back-end plumbing." It wasn't. It was the thing that turned TrackMyRupee from an expense tracker into the product I'd been looking for in the first place. The app I couldn't find had to be correct, boringly and provably correct, or nobody should trust it with a net worth number.

![Accounts: each one with a balance that has to be right]({{ "public/img/blog-images/tmr-year-accounts.png" | relative_url }})

## It was always a phone app first

One thing the screenshots made me realise: I've been designing for the phone from the beginning, even when I didn't plan to.

The first thing I added after the basics was a PWA, on 2 January. That's why every image in this post has a phone sitting in the corner. Here's June, when I added a daily mode built for the one-handed glance at "how much can I spend today?":

![June: daily mode, on desktop and phone]({{ "public/img/blog-images/tmr-year-daily-mode.png" | relative_url }})

Because I'm the user. When I buy chai, I'm standing on a road with a phone in my hand, not sitting at a desk. If logging an expense takes more than a few seconds, I won't do it, and an app you don't open is just a hobby project.

This December I finally did a proper mobile pass across the whole app. Tap targets, type sizes, risky actions moved into menus, every page saying things once. Eight phases of small, unglamorous fixes. Nobody will ever tweet about them. They're the difference between "works" and "feels right."

## Autumn: the part nobody sees

October and November were my busiest months, with about 260 commits in each. And almost none of it is visible in a screenshot.

It was a family-sharing foundation, an insights engine, a guided setup for new users, a security audit and its fixes, docs, and translations. The kind of work where you spend a week and the app looks exactly the same.

I used to think that meant I was being unproductive. Now I think it's what separates a project from a product. Screenshots show the surface. Everything that actually earns trust lives underneath.

![November: guided setup for new users]({{ "public/img/blog-images/tmr-year-guided-setup.png" | relative_url }})

## The honest part

I said I'd include the things I normally leave out, so here's one.

Building it was the easy part.

I looked at my Search Console data while writing this. Over the last sixteen months, TrackMyRupee got a little over 500 clicks from Google, and roughly four in ten of them were people searching for the name itself. In other words, people who already knew me. The traffic from strangers who don't know I exist is tiny, and it has been shrinking since August.

That's humbling. I spent a year building the product I wanted, and the market's answer so far is a polite shrug.

But I've made peace with a few things:

- A privacy-first app is a *slow* sell. There's no "install, tap allow, done" moment, and nobody searches for a thing they don't know exists.
- The people who do try it seem to genuinely care about it. That's a smaller crowd, but it's the one I built this for.
- I'm still the first and most demanding user. I use it every day, and when it annoys me, I fix it.

If you're building something in public and the numbers look small, you're not alone. Neither of us is doing it wrong. We're early.

## What a year taught me

**The short version:**

- Scratch your own itch, but be specific. "Track money" is a category. "Track my money, by hand, without handing over my SMS, and have it add up properly" is a product.
- Say what you won't do. Refusing SMS access and bank linking got me more attention, from the right people, than any feature.
- Your tagline is a diary. Mine changed seven times because I kept finding out what I'd built.
- Boring correctness wins. A ledger nobody sees beats a feature everybody notices.
- Ship the ugly version. If I'd waited for the pretty one, there would be no story to tell.
- Visibility is its own job. Building and being found are two different skills, and I only practised one of them.

## What's next

I don't have a grand roadmap to announce. I have a list of things I want to be true:

- More people finding this without already knowing my name
- Family accounts that actually work for a household
- Insights that tell you something you didn't already know
- A product that's still honest about what it won't do

If you've ever felt that dread on the 20th, or tried five apps and ended up in a spreadsheet, or just don't want to hand your messages to a stranger, I'd love for you to try it.

👉 **[Try the live demo](https://trackmyrupee.com)**, no signup needed.
👉 **[Read the code on GitHub](https://github.com/OmkarPathak/django-finance-tracker)**, every line.

And if you're building something of your own in public, tell me about it. Reply, comment, send me a message. I'd honestly love to hear what you're making, and where you're stuck.

Thanks for reading, and thanks to the handful of people who've already tried it and told me what was wrong. You made it better.

Here's to year two.

*Omkar*
