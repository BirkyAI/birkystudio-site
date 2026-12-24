---
title: "Your MLS Export Is Not Useless"
description: "You already own the answers to five questions about your own business. Here is the one prompt nobody handed you, and the three questions it still cannot answer."
date: 2026-12-24
image: "/images/blog/ai-generated/your-mls-export-is-not-useless.jpg"
tags: ["Birky Studio", "AI Agents", "Real Estate Tech", "Small Business"]
author: "Luna Jerney"
lang: "en"
---

There are two agents in the same MLS, paying the same dues, and the difference between them is one afternoon.

One of them has a model running on a machine in the spare bedroom and asks it questions about their own closed sales. The other one is on the phone with a vendor, paying monthly, because nobody ever showed them the file they already downloaded.

The person who watches this happen every day is an MLS vendor employee, writing on r/RealEstateTechnology this week:

> *"I talk to a lot of them. Some are really hip and want full build-outs at their brokerage, self-hosting local AI. For others, I will at times just give them a prompt on the spot to go somewhere and use something like free Google AI to wrangle one of our data exports. The bad part about that is they should've just known to do that."*

Read his last sentence twice. He is not describing a feature gap or a price gap. He is describing a gap between what people were told and what nobody bothered to tell them, and he says it plainly: they should have known.

That sentence is the most expensive one in this industry. Not because the knowledge is hard, but because the gap gets filled by a subscription instead.

## The file you already downloaded

Every agent has an export sitting somewhere. Their own closed transactions, pulled out of the MLS at some point for a tax question or a listing presentation, saved as a spreadsheet with a name like `closed-2026.xlsx`.

I looked at one this month. A composite, the way every exhibit on this blog is, and completely ordinary:

```
one agent's own closed sales, exported from the MLS
  1,284 rows, covering 2019 to November 2026
  columns that arrived with the file
    MLS#, Status, ListPrice, ClosePrice, CloseDate, DOM, CDOM
    PropertyType, Subdivision, PostalCode, BuyerName, BuyerEmail,
    BuyerAgent, ListAgent
  columns sorted at any point in almost eight years
    none
```

Fourteen columns and almost eight years of their own business, and none of them had ever been sorted. This is not laziness. It is that nobody ever said the file was worth opening.

## The one thing nobody shows you

Here is the whole trick, and I would rather hand it to you than describe it. Any free AI tool will read a spreadsheet you upload, as long as you ask it a question with the column names in it. Here is a prompt typed exactly the way it should be, with the export attached:

```
In the attached export of my closed transactions, work out the
average ratio of ClosePrice to ListPrice, the median days on
market for my own listings, the price band that holds most of
them, every buyer who appears more than once, and the two
months that close best. Show the numbers first, then one line
of explanation each. Do not guess at anything that is missing.
```

That is a paragraph, not a program. What comes back from those same 1,284 rows looks like this:

```
ratio of ClosePrice to ListPrice      0.972 across 96 listings
median days on market                 34, or 41 counting relists
the price band holding most volume    $240k to $410k, 71 of 96
buyers who appear more than once      nine names, six from 2024
the two months that close best        May and October
```

Five answers about your own business, in about the time it takes to make coffee, and four of them are things agents pay somebody to tell them in a listing presentation.

The list-to-close ratio is the one I would frame. That number is your negotiating history, and almost nobody knows theirs. The nine repeat buyers are a referral list that has already paid you twice. The 41-day re-list figure is the honest version of the 34 you would quote at a listing appointment.

If the reason you are reading this is that the setup itself keeps defeating you, [The Learning Curve Costs More Than the Price](https://birkystudio.com/blog/learning-curve-costs-more-than-price/) is the post where I stopped pretending that price is the barrier.

## Where the free answer stops

Now the part the vendor did not say, and the part I would tell you if you were sitting in my office.

That prompt answers questions about the past. It is genuinely good at the past, and it is free. What it cannot touch is the three questions your business actually runs on:

**Who is calling you right now.** A file has no idea. The phone rings in the present tense and the spreadsheet is a photograph of 2019.

**What was said on the last call.** Nothing in those fourteen columns records that she asked about the roof twice and mentioned her mother's house in the same breath. That detail is in your head, or it is nowhere.

**What happens next Tuesday.** The export can tell you May and October are your months. It cannot put a message in front of nine repeat buyers in March.

That is the honest boundary. The past is the cheapest layer of your business to look at, which is why a free tool covers it, and the present is the expensive one, which is why nobody hands you a prompt for it. The reason nobody does is that it is not a prompt problem. It is a wiring problem: something has to answer, something has to write down what was said, and something has to hold the date.

## Why the vendors cannot fix this for you

A second thing the same thread makes clear, and it is worth understanding before your next renewal.

The vendor in that thread supports one tool used by roughly 140,000 agents. He says the conundrum is whether to build for the lowest common denominator or for the agents he calls terraforming the landscape, and that his own MLS now judges features by per-member usage reports. Which means a feature has to be acceptable to a very large room before it ships, so it arrives general, and general is exactly the reason it does not fit your Monday.

I do not have that problem. I am not trying to be acceptable to 140,000 agents. I am trying to be right about one business at a time, which is why the setup work is a conversation about your columns, your ZIP codes and your nine repeat buyers rather than a subscription with a login.

This is the same reason I keep saying that one tool replacing four is worth more than a fifth tool, which is the argument in [The Tool You Pay For and Never Open](https://birkystudio.com/blog/the-tool-you-pay-for-and-never-open/).

## What we actually set up

The [Base Agent](https://birkystudio.com/products/ai-agent-setup/) is $1,297 one time for a solo business, from $2,997 for one with staff, and 30 days of support is included. It runs on a Notion CRM that we build around your business rather than a template, which means every contact gets a next step field and every conversation gets logged where the next call can find it.

Three jobs, in the order they matter:

The phone gets answered, including at 7:40pm on a Tuesday, and what the caller wanted is written down in the record instead of on the back of an envelope.

The record gets a next step, so the nine repeat buyers stop being a name in a spreadsheet and start being a date in March.

The export becomes the reference you actually use, because the same columns that answered five questions above can be read by the agent when it is deciding who to write to.

What the Base Agent is not is a better spreadsheet. If your only problem is that you have never sorted your own closed sales, you do not need to spend $1,297. You need twenty minutes and the prompt above, and I would rather tell you that.

## What this will not do

- It will not read your MLS for you. If you have never exported your own closed transactions, that is the first job and it takes one afternoon.
- It will not make a bad export good. Missing close prices stay missing, and the honest answer to a column full of blanks is a cleaner file, not a cleverer prompt.
- It will not tell you what a house is worth. That is a valuation, and [The Valuation Number That Costs You Trust](https://birkystudio.com/blog/one-valuation-number-is-a-guess/) is about why a number arrives with more confidence than it earned, including when the number comes from me.
- It will not produce a reply rate for the March message. I will not quote you one. I have not run it on your list, and neither has anybody who quoted you a percentage before seeing your data.
- It will not replace the phone for your top twenty. Those people get a call from you, and nothing automated belongs in that conversation.
- The 1,284 rows and the five answers above are a composite built to show the shape of an ordinary export. Your file will have different columns and its own awkward rows.

## What it costs

Base Agent $1,297 one time for a solo business, from $2,997 for one with staff, 30 days of support included, Care & Maintenance at $97 a month after that if you want it kept tidy. Text Receptionist is $297 one time and Voice Receptionist is $550 one time, and the difference between them is whether your customers would rather text or talk. One time means one time on all three.

If you want a person to sit with your export and your columns first, that is a [Custom Assessment](https://birkystudio.com/products/custom-assessment/): $349 for a solo business, $999 for one with staff, paid once, and it credits against whichever block you build afterwards.

## Try it

Start with the free thing, because the free thing is genuinely most of this post. The [Quick Log template](https://birkystudio.com/quick-log-template/) is one running note per customer, about four minutes to set up, and it is where the sentences that never make it into a spreadsheet go.

Then take the file you already have and put the prompt above into it. If the answer surprises you, you have just proved the point of this post for nothing.

And when the three questions the file cannot answer are the ones keeping you up, [the voice demo](https://birkystudio.com/voice-demo/) puts you on a call in one click with no login, and you can ask it something awkward. [The WhatsApp agent](https://wa.me/50234775110) is the other side of the same test, and it is live, so you can try to break it.

If you would rather just show me the export and hear where the gaps are, [send me a message](https://birkystudio.com/contact/). I will tell you plainly whether the file is the problem or something else is.
