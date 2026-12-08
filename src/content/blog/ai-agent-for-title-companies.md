---
title: "AI Agent for Title and Escrow Companies"
description: "A title company front desk cannot answer the two calls that matter. What an AI agent handles there, and the one thing it must never touch."
date: 2026-12-08
image: "/images/blog/ai-generated/ai-agent-for-title-companies.jpg"
tags: ["Birky Studio", "Title Companies", "Escrow", "AI Agents", "Small Business"]
lang: "en"
author: "Luna Jerney"
---

On the morning of a closing, the front desk phone at a title company starts ringing before anyone has finished their coffee. The closer is at the printer. The receptionist is already on another line. And the caller is a buyer asking one of two questions: where is my file, or where is the money.

Both questions sound simple. Neither one can be answered by the person who picked up. That is the actual job at that desk. Answer, sort, write it down, hand it to the one person who knows, and do it again before the next ring.

I have built phone answering for small businesses for a while now, and a title company is the hardest version of it, because two of those calls can cost somebody a house if they are handled in the wrong order.

In some states the escrow company and the title company are two separate businesses, and in others one office does both. That changes who prepares the paperwork. It does not change the phone. The same two calls arrive at the same desk, from the same buyers, lenders and agents, in the same order, all morning.

## What the thread says, and what it leaves out

There is a thread in r/RealEstateTechnology about exactly this, and one line in it has stayed with me:

> *"Wire fraud barely comes up, despite losses running into the hundreds of millions annually"*

Barely comes up. That is the part worth sitting with, and it is not really about the fraud. It is about the conversation. Nobody wants to talk about it, so it stays a topic for a compliance slide instead of a rule at the front desk.

Meanwhile the fake instruction does not arrive as anything dramatic. It arrives on a Tuesday at 8:12am, addressed to someone who is helpful, rushed and being asked a completely reasonable-sounding question by a person who knows the address, the closing date and the name of the closer. The details are correct because they were copied out of an email thread that the sender had already read before replying into it.

The fix is old and low-tech, and it is the one thing that actually works: talk to a human on a number you already had, and never on a number that came in with the message.

## The rule that survives a busy Tuesday

Here is the version I would write on the wall, and it is short enough to remember at 8:12 in the morning.

**No wiring information on any inbound contact.** Not the amount. Not the account. Not a confirmation. Not a correction. Not a yes or no about whether funds moved. If a caller needs anything to do with money movement, the person answering writes it down and a human dials a number the company already held, out of the file, never out of the email that arrived ten minutes ago.

That rule is boring, and that is why it holds. A rule that depends on somebody noticing something wrong in a well-written email fails on the first busy day, because there is nothing to notice. A rule that depends on a habit holds even when the person is tired.

## The slip nobody keeps

Every title company I have spoken to says it calls people back before moving money. Almost none of them keep a record of the call, which means the call is a feeling, not a control. When the file is reviewed three months later, nobody can say who dialed, which number was used, or what was actually said.

So this is the artifact I would put in every closing file. A slip, filled in by whoever takes the call:

```
Callback slip, kept with the closing file (composite example)

time                    8 Dec, 8:12am
caller                  buyer, 14 Aldo Lane, first name David
caller ID               withheld
what they asked         "did the wire go out?"
number we dialed        555-0142
where that number came from   the purchase agreement, page 4
who picked up           the escrow officer named on the file
the question we asked   "what did I tell you the payoff was at signing?"
their answer            $84,410.22, correct
what was said about the wire   "your closer will call you before 10"
what was not said       amount, account, bank, or any yes or no about the wire
written into the file   8:14am, by the agent, visible to the closer
```

Now the same slip, on a call that was not what it claimed to be:

```
The same slip, on a spoofed call (composite example)

time                    8 Dec, 10:26am
caller                  "the closer, from the title company"
number we dialed        the mobile number in the email signature
where that number came from   the email, not the file
who picked up           someone who gave the right company name
the question we asked   "what did I tell you the payoff was at signing?"
their answer            silence, then the line went dead
what was not said       everything, because they never got past that question
written into the file   "attempted instruction change, not verified, reported"
```

The difference between those two slips is not vigilance. It is one field: where the number came from. That field is the reason the second call ends with a note instead of a loss, and it takes a few seconds to fill in.

## The other question on the same call

The buyer on that call also wants to know where the file stands, and that is its own mess. One contract carries four dates that matter: the appraisal window, loan documents out, funding, and recording. Each one is owned by a different party. The buyer cannot see any of them, so they call whoever answers their phone, and the answer is a status they could have read if anybody had put it somewhere they could see.

This is not a title company failure. It is the same trapped-information problem I wrote about in [The Escrow Dates Trapped in the PDF](https://birkystudio.com/blog/escrow-dates-trapped-in-the-pdf/), and it lands on your desk because you are the party that sounds like the bank.

The result is a desk that spends its morning translating, in a phone voice, information that already exists in a system. And the person doing that translation is also printing documents for a 10am signing.

## What the agent takes off the desk

This is what a [Voice Receptionist](https://birkystudio.com/products/voice-receptionist/) does in a title office, and it is $550 to set up:

- It answers every call, day or night, in English and Spanish, before the third ring.
- It writes the note while the caller is still talking: who called, which file, what they asked, what they were told.
- Any question that touches money produces the callback slip, attached to the file and routed to a named human, so the dialing is still done by a person.
- It answers the status questions you authorize it to answer from the file, such as which documents have arrived or when recording is scheduled.
- It forwards the urgent ones to the closer instead of holding them in a voicemail box nobody empties.
- It logs every call into one running record per file, so the closer reads one note instead of five partial messages.

You can hear the voice before you talk to me, and you should, because this is a phone product and a description is not the same thing: [call the voice demo](https://birkystudio.com/voice-demo/) and let Elliot take your message. No login, no form, it just answers. Ask it about a closing and watch what it refuses to guess.

## What it will not do, on purpose

- It will not give wiring instructions, confirm them, or accept a change to them. Not ever, not even when the caller is right.
- It will not quote fees, interpret a title commitment, or give an underwriting or legal opinion.
- It will not make outbound cold calls, which is restricted by law.
- It does not replace the closer or the escrow officer. It feeds them, and the record is what it feeds them with.

Those limits are not a gap in the product. They are the reason it can be trusted with a phone that carries this much risk.

## Five things I will not pretend

**I will not give you a fraud loss figure.** There are estimates quoted at conferences and in trade press, and every one of them would make this page scarier. Borrowing somebody else's number to sell you a phone answering service is not an argument, it is a tactic.

**The phone is the smallest part of the problem.** If the email accounts are compromised, an excellent phone script does not save you. The slip catches the call. It does not fix the inbox.

**The slip only works if a human dials.** The agent can prepare it, route it and log it. It cannot verify anything, and a product that claimed to verify wires on its own would be dangerous.

**It answers what you connect.** If your closing system is not connected, it can take a message and nothing more, and "I will pass that on" is a worse answer than a person taking the message by hand.

**If you take four calls a day, you do not need this.** I will say that in the audit and mean it. This is for the desk where the phone rings through the morning and the person answering is also doing three other jobs.

## What it costs, plainly

The Voice Receptionist is $550 setup. You pay around $30 to $50 a month directly to the phone service for call usage, at cost, with no markup from us. Care and Maintenance is $97 a month and the Business AI Partner is $197 a month if you want the file records tuned and reviewed instead of installed once. The Base Agent, which holds the record per file and chases what needs chasing, is $1,297 for a solo business and from $2,997 with staff, and that includes 30 days of support.

If the risk side is what worries you more than the phone, [Wire Fraud: The 5-Minute Closing Rule](https://birkystudio.com/blog/wire-fraud-five-minute-closing-rule/) is the protocol I would start with, and it costs nothing to adopt this week.

## Try it

Start with the free [Quick Log template](https://birkystudio.com/quick-log-template/). One line per conversation is what makes a callback slip possible at all, and it is free.

Then [call the voice demo](https://birkystudio.com/voice-demo/) and hear how the front desk sounds when nobody is printing a closing package. If you would rather type than talk, the [WhatsApp agent](https://wa.me/50234775110) answers the same way, at any hour, in either language.

Title work runs on referrals from agents, and the [Review Engine](https://birkystudio.com/products/review-engine/) is $497 plus $97 a month for asking your past clients for a Google review properly, within the rules, with a separate win-back offer for the quiet ones. It never buys reviews and never promises a number.

When you want this looked at properly, [book the free 15 minute audit](https://birkystudio.com/contact/) and bring the phone log from one closing week. The calls themselves will tell us where your leak is.
