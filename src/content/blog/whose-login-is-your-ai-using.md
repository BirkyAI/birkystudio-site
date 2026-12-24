---
title: "Whose Login Is Your AI Actually Using?"
description: "The AI you connected is riding on somebody's seat login. Here is the one-page access receipt we hand an owner before anything gets connected."
date: 2026-12-16
image: "/images/blog/ai-generated/whose-login-is-your-ai-using.jpg"
tags: ["Birky Studio", "AI Agents", "Small Business"]
lang: "en"
author: "Luna Jerney"
---

On 8 December, OpenAI shipped a real estate version of its assistant, with connectors into the customer databases agents already use. A week later, according to the thread quoted below, one multiple listing service moved to close that off after learning that agents were handing their listing logins straight to AI assistants.

Both stories are being read as a warning about accuracy, and accuracy is the smaller problem. A wrong answer is visible. The client sees it, you correct it, everyone moves on. The quieter question is the one nobody put on the launch slide: whose login is the assistant using, and who decided it could use that one?

Here is how the agent who raised it put it:

> "A login handed to a tool is access the MLS never licensed. Brokerages are also being told to review connected-app permissions and data retention before rolling any of this out. If your team uses AI with CRM or MLS data, who set up the connection, and can you see what it accessed?"

That is a permissions question, and it belongs to you whether you bought the assistant last week or two years ago.

## Two different failures

One failure is an answer that is wrong. The other is access nobody granted on purpose.

The first one is annoying and recoverable. The second one is invisible. It arrives in a connection made once, by somebody who has not thought about it since, and then it runs every night at two in the morning, reading whatever it can reach. You find out about it on the day a broker, an insurer or an auditor asks you a question you cannot answer, and the honest answer at that moment is usually "I would have to check."

Accuracy problems announce themselves. Access problems wait.

## The seat is the credential

Almost every small team installs an assistant the same way: on whichever login was already open in the browser. Three things follow from that, and none of them is about which model you picked.

**The scope is whatever that seat could see.** If the connection was made through your own owner login, you handed the assistant every record an owner can open, including the ones the job never touches. Most platforms offer a narrower credential than the one you used. Almost nobody asks for it, because the wide one was already signed in.

**The access belongs to a person, not to the business.** When the assistant rides on the newest agent's seat, the automation is one person's setup. It works right up until that person changes their password, and then a follow-up sequence that has been running for eight months stops without telling anybody.

**The day somebody leaves is the day your records get an orphan.** Either the access walks out with them and the automated work stops, or the login stays switched on inside an account that no longer belongs to you. Most owners I talk to cannot say which of those two happened last time.

## The one page we hand over

Access is a document problem before it is a technical one. If you cannot write down what the assistant can reach, you do not actually know what it can reach.

So this is what goes to the owner after any connection is made. One page, four columns, no support ticket needed to read it.

```
SYSTEM            WHAT IT MAY DO            WHOSE ACCOUNT       HOW YOU REVOKE IT
Website forms     read new enquiries        your domain         switch the key off
Email             read and send replies     your mailbox        remove it in settings
WhatsApp          read and send messages    your number         end the session
Notion CRM        read and write records    your workspace      remove the member
Calendar          read and create bookings  your calendar       revoke the permission
MLS / IDX         nothing, not connected    not connected       not connected
```

That example is a composite for a small brokerage, not one client's document, but the shape is the point: every row answers the same three questions a broker asks in the first five minutes of an audit. Which system, on whose account, and how do I take it back.

The last row is deliberate. We do not connect to your MLS. The Base Agent runs on its own small always-on server in your name, connected to your website, your email and a Notion CRM built for your business, and property search sits outside what it does. That costs you something real: when a client asks for a listing's history, a person still looks it up by hand. I would rather say that plainly than draw an arrow into a system we have no licence to touch.

If the walk-through is the part you want help with before anything gets connected, the first step is simply [telling us what you use today](https://birkystudio.com/contact/), and we walk you through what each tool can reach, so you leave knowing which connection you would be handing over next.

## The day the password changes

Care is the subscription nobody wants, right up until a person leaves.

So there is a drill, and it takes about twenty minutes. Disable the login the connection was made on, on purpose, and watch three things: what keeps running, what stops, and what the log says the connection read in the last thirty days. If nothing stops, you never knew what it was reading. If everything stops, you have just found the single point of failure you were calling automation.

That drill is the whole reason the monthly plan exists. Access drifts. People leave, somebody shares a password in a hurry, a new tool gets connected by whoever was on the laptop that afternoon. None of that is malicious. It happens because access is never anybody's named job.

A version of the same thing happens after the sale, when the record has to travel and nobody wrote down what the assistant actually knew: [Who Can Open Your Client's File?](/blog/who-can-open-your-client-file/) is the custody half of this argument, and [What Leaving Your CRM Actually Costs](/blog/what-leaving-your-crm-actually-costs/) is the exit half. The limits on what the assistant may decide on its own are set out in [The Five Questions Your AI Must Never Answer](/blog/the-five-questions-your-ai-must-never-answer/).

## What it will not do

Five things worth saying plainly, because an ownership story that oversells itself is just another vendor pitch.

- It will not audit connections you made before us. We can tell you what we find. I cannot promise nothing was granted in 2023.
- It will not widen a platform that offers one admin key and nothing else. Some systems give you full access or none. When that happens the honest answer is to connect it and write down why, or to leave it alone.
- It will not make an unlicensed integration licensed. A tidy receipt is not a data agreement, and I am not your lawyer.
- It will not revoke itself. The drill is a calendar item, not a feature. Somebody has to run it, and that somebody is usually a human with a reminder.
- It will not fit every firm. We build on Notion, on a server in your name. If your brokerage mandates a specific CRM, that is a different conversation and I would rather have it early than late.

## What it costs

The Base Agent is $1,297 one-time for a solo owner and from $2,997 for a business with staff, including the Notion CRM and 30 days of support. The audit above is $0. Ongoing upkeep is $97/mo, and the partner plan that adds a monthly optimisation call and priority support is $197/mo, month to month with no contract. Prices are frozen as of late 2026 and written in USD.

## Try it

Start here, it is free. The [Quick Log template](https://birkystudio.com/quick-log-template/) is the one page I use to write down what matters after a call before it goes fuzzy. Two minutes, no account needed.

If you would rather hear a live assistant than read about one, call the [voice demo](https://birkystudio.com/voice-demo/) and ask Elliot anything about a property. No login, no sales call, it just answers.

The [WhatsApp assistant](https://wa.me/50234775110) shows the other half of a bounded setup: it handles what it can, and hands the rest to a human instead of guessing.

If you want somebody keeping the access page current every month, that is the [Business AI Partner](/products/business-ai-partner/) at $197/mo.

And if the connection question is the one that has been sitting unanswered at your place, [book the call here](https://birkystudio.com/contact/) and we will walk the accounts first, before anything gets connected.
