---
title: "AI Photo Disclosure: The Original Nobody Kept"
description: "A year after photo disclosure rules took effect, the question is not whether you labeled the altered image. It is whether you can produce the original today."
date: 2027-01-01
image: "/images/blog/ai-generated/the-original-photo-nobody-kept.jpg"
tags: ["AI Agents", "Birky Studio", "Real Estate", "Compliance"]
lang: "en"
author: "Luna Jerney"
---

An agent on r/RealEstateTechnology described the change better than any vendor page has, in one sentence:

> "A listing photo used to be one file. Now it can be an original, an edited version, a flag saying it was edited, and a label that has to follow it to the MLS, the agent's site, and syndication."

That is the whole shift. A photo used to be a picture. Now it is a record with parts, and the parts have to stay together while the picture travels.

California's AB 723 took effect in January 2026, and CRMLS went further than the law did: the original has to appear immediately before or after the altered image, and each altered image has to carry its own label. A line in the remarks saying photos may be virtually staged does not satisfy it. The rule is one year old this month.

You would think a year is enough time for the industry to have solved it. What I notice instead is that the question has changed shape. Nobody asks me whether they have to disclose anymore. They ask me how to find the original.

## A year in, the label is the easy half

Labeling is a sentence. You know the photo was altered, you write the sentence, it sits under the picture. That part people have accepted.

Retrieval is the half nobody planned for, because it is a filing problem, and filing problems do not show up on the day you publish. They show up on the day somebody asks. That somebody is usually your broker, your client, a buyer's agent with a question about a room, or a compliance sweep that lands in the second week of January with a Friday deadline on it.

At that moment the label on your website is worth nothing on its own. What is worth something is being able to point at the original for image 14 of 31, on your own screen, without calling three people.

## What the request looks like from the inside

This is a composite. It is not one client's file, but every line of it is a line that happens:

```
day   what was asked, or what was tried                       found   min
  0   broker: send me the originals for listing 4471 by Fri   -         3
  0   the delivery folder from the photographer               no       12
  1   the MLS image export                                    no       18
  1   the media library on our own website                    no       22
  2   the shared drive, three folders deep                    some     34
  3   the photographer, out of office until Monday            -         6
  6   the photographer's archive, sorted by date taken        yes      41
  6   matching 31 edited files to 31 originals by eye         -        95
  8   relabeling and re-uploading the MLS image set           -        48
  9   re-uploading the website gallery, different crops       -        26
 12   the reply to the broker                                 -         9
```

Eleven lines, and the minutes add up to 314, which is five hours and fourteen minutes, spent on one listing to answer a yes or no question.

Read lines six to eight again, because that is where the real finding is. The originals existed. Nothing was lost or deleted. The photographer still had them, sorted by date, on an archive she could reach in six days because she was on vacation. The file was never in danger. It was only unfindable, which on a Friday deadline is the same thing.

Now change one condition. Suppose her studio deletes originals after ninety days, as plenty do, because storage costs money. The reply on day 12 is not a link. It is a sentence you have to write to your broker, and no software on earth can help you at that point.

## Why the log always looks the same

**The pair splits at the editing step.** The moment somebody replaces the sky or drops furniture into an empty room, the edited file usually takes the original's name, or the original goes into a subfolder nobody will open again. The pair is intact right up until the alteration, and that is the exact second it comes apart.

**The MLS takes one file per image.** There is typically no field that says this photo was altered and no field for the label, so the label goes into the remarks, a note in the office, or nowhere. The image arrives. The label and the original do not.

**Nobody owns the pair after delivery.** The photographer considers the job finished at delivery. The agent's job is to publish. The person who uploads to the website is often a different person again. A record with no owner has no deadline, and a record with no deadline is the same record you will be hunting for in a year.

There is a fourth reason, and it is the one I keep coming back to: the same photo is now four jobs at once, capture, alter, label and carry. I went through that in [Why Every Listing Photo Is Now a Pair](/blog/every-listing-photo-is-now-a-pair/) in October, and the point has not aged: the work grew by three steps and nobody hired anyone.

## What a twenty-second answer looks like

This is the record I want in the folder for every altered image. One block per photo, one file, one place:

```
file             villa-04-edit.jpg
altered          yes, sky replaced
original         villa-04-raw.jpg, same folder, same day
label            the wording your state and board require
published at     MLS 4471, site /listings/4471, portal feed
original shown   immediately after, MLS and site
recorded by      agent, the day the delivery arrived
```

The label line is a placeholder on purpose, because I am not going to write your disclosure wording for you. Your state and your board decide that sentence, and a vendor who hands you a generic string is selling you a false comfort.

Everything else in that block is fillable by a machine on the day the photos arrive. File name, altered flag, original path, the label, where the pair was published, where the original is shown, and who recorded it. Seven fields. If they exist, the broker's request takes twenty seconds. If they do not, you are on line six of the log above, waiting on a photographer who is out of office.

## The test you can do this week

Pick three photos from your current listings that you know were altered. Not the ones you think were altered, the ones you know, because you asked for the sky or the furniture. Then try to produce the original for each of them before lunch, and answer three questions honestly:

1. Where is the original, exactly, and can you open it right now?
2. Could somebody else in your business find it without calling you?
3. Does the label still exist where the photo is published, on the MLS and on your own site, not just in the version you sent the photographer?

If any answer is *I would have to ask*, that is your finding for the new year, and it cost you nothing to learn it on a quiet day instead of a Friday.

## What the agent actually does

Three jobs, and none of them is judgment.

**Pairs the files at intake.** When the delivery arrives, the agent reads the edited set against the originals, matches them by name and capture time, and writes the seven fields above before anybody publishes anything. That is the one moment the pair is easy to build, and the only moment it is cheap.

**Carries the label with the file.** The label gets attached to the image record rather than to a paragraph of remarks, so it goes out with the photo instead of being retyped at each stop.

**Answers the request.** When the broker's sweep lands, the reply is a set of links pulled from the record, not a morning of scrolling. Same record, same seven fields, one evening instead of two weeks.

The Base Agent is $1,297 one-time for a solo business, and it is what fills this record and answers the question later: it catches the inquiry, writes the note into the Notion CRM it comes with, and keeps the photo log beside it, so the answer survives the phone call. What I want to say plainly is that the record is not a feature you buy for compliance week. It is the same record that tells you what a client asked you in November.

One stop deserves its own mention, because it is the one you control completely: your own website. A gallery that renders only the pretty version is where the label quietly dies, and nobody audits it because it looks right. [Professional Website](/products/website-professional/) is $999 one-time: a bilingual site built to rank, with a gallery we set up to publish the pair and the label together, instead of a photo grid you refill by hand. Domain and hosting are not included in that price, and you provide the photos, which in this case means you provide the pairs.

## What this will not do

**It will not decide whether a photo needs disclosure.** A rendering, a sky swap, a lawn that got greener, a room staged with furniture that was never there: somebody has to make the call about what counts in your state, and that somebody is a person, not a bot. We wrote up the shape of that rule sheet in [The Five Questions Your AI Must Never Answer](/blog/the-five-questions-your-ai-must-never-answer/).

**It cannot label a photo nobody flagged as altered.** The record starts with the person who edited the file. If the editing happened at a desk nobody told you about, the machine will happily file an unaltered image.

**It cannot recover an original that was deleted.** If your photographer keeps originals ninety days, software does not extend that. A retention agreement does. That is a conversation, not a build.

**It cannot fix an MLS that has no field for it.** Some image systems now carry a flag, some carry nothing, and syndication endpoints carry neither. We can keep the record and publish the pair correctly on your own site. We cannot make a portal accept a field it does not have.

**It is not legal advice.** I am a business owner who builds systems, not a lawyer, and the rules differ by state, board and MLS. California's AB 723 and the CRMLS requirement are one example, not the whole map.

## The arithmetic, on your own numbers

I am not going to put a penalty figure in this post, because I cannot verify one and a made-up number in a compliance post is worse than no number. Here is what I can measure.

One listing's retrieval, at the shape printed above, is 314 minutes. Say it happens twice a year, because it will happen whenever a broker sweeps a batch of files. That is 628 minutes, ten hours and twenty-eight, and at the $90 an hour I use for my own time it is $942. That is before you count what a re-shoot costs if the originals turn out to be gone, and before you count the part nobody invoices, which is the afternoon you spend feeling like the file got away from you.

$999 for a site that publishes the pair and the label together, with the record sitting behind it, is about what two of those retrievals cost. I would rather sell you the boring version than the rescue.

## Try it, it costs nothing to look

Start with the free [Quick Log template](https://birkystudio.com/quick-log-template/). It is a one-page record for a person rather than a photo: what they wanted, what is stopping them, the date you owe them an answer. Fill in three clients and you will see the same shape as the photo record above, which is on purpose. One place, same day, or it did not happen.

Then call [the Elliot voice demo](https://birkystudio.com/voice-demo/) and ask it something it cannot know, like whether a specific listing's photos were altered. Watch what it does when the answer is not in the record. That refusal is the behavior I want holding your client files.

If you want the paper system that keeps a listing's facts, photos and follow-ups in one place, [THE REAL ESTATE SYSTEM](https://notionforrealestate.gumroad.com/l/ocuwss) is the paid template, and it carries the same seven-field photo record as a page you can duplicate.

If the honest answer is that you have more than one thing broken, the [Custom Assessment](/products/custom-assessment/) is $349 solo, or $999 for a business with staff, and the fee credits in full against the blocks you go on to buy. It is a 45-minute interview and a written plan that names which parts fix which problem, including the ones that are not about photos at all.

And if you would rather just ask me a question, [tell me which listing you would struggle to prove today](https://birkystudio.com/contact/) and I will tell you where I would start, even if the answer is that you do not need me for it.
