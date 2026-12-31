---
layout: default
title: "Cold emails going to spam: what I check, in order"
description: A step by step checklist for when cold emails start landing in spam, from authentication and blocklists to list quality, volume and recovery.
permalink: /going-to-spam/
updated: 2026-12-07
---

When emails start landing in spam, it's tempting to rewrite the copy first. That's usually the last thing to check. This is the order I go in, from quickest to slowest.

## 1. Authentication

Send an email from the affected mailbox to a Gmail address you own. Open it, three dots, **Show original**. SPF, DKIM and DMARC should all say `PASS`.

If any of them fail, stop here and fix that first. The [DNS setup guide]({{ '/dns-setup/' | relative_url }}) covers each one. Common causes: someone edited the DNS, a second SPF record got added, or DKIM was never switched on in the admin console.

## 2. Blocklists

Check the sending domain, and the tracking domain if you have one, on [MXToolbox](https://mxtoolbox.com/blacklists.aspx) and [MultiRBL](https://multirbl.valli.org/).

If you send through Google Workspace or Microsoft 365, the IPs are shared, so focus on domain listings. Spamhaus is the one that really matters. Most of the small lists don't affect much.

## 3. Google Postmaster Tools

If you send enough to Gmail users to have data, look at domain reputation and spam rate in [Postmaster Tools](https://postmaster.google.com/). A spam rate above 0.3% or reputation showing "Bad" tells you the domain itself is in trouble, not just one campaign.

## 4. Placement test

Run a test through [GlockApps](https://glockapps.com?fpr=saurav-e7d6bd){:rel="sponsored nofollow"} (affiliate link) or [mail-tester](https://www.mail-tester.com/) using the exact email from the campaign. That tells you whether it's every provider or just one. Gmail-only and Outlook-only problems usually have different causes.

## 5. The list

Look at bounces on recent campaigns. If they're over 2%, the list is the problem. Old scraped lists and unverified exports are the usual cause. Verify everything before it goes into a sequence.

## 6. Volume

Did anything change recently? More emails per mailbox, new mailboxes added straight into campaigns without warmup, or a big jump in one day? Compare against the [sending limits]({{ '/sending-limits/' | relative_url }}).

## 7. Content

Now look at the email itself:

- Links: how many, and where they point. A shortened link or a link to a domain with a bad reputation can do it alone.
- Tracking: try turning open tracking off and see if placement changes.
- Images or attachments in a first email.
- Copy that reads like a mass email. Spam filters learn a lot from how people react, and people react badly to emails that are obviously sent to a thousand others.

"Spam words" matter less than people think. Bad reactions from recipients matter a lot more.

## Recovering

If the domain is in trouble:

1. Pause cold sending on the affected mailboxes.
2. Keep warmup running.
3. Wait 1 to 2 weeks, then run a placement test.
4. Restart slowly, the same way you would a new mailbox.

If Postmaster shows the domain as "Bad" and it doesn't move after a couple of weeks, it's often quicker to retire the domain and move to a warmed backup. This is why I keep spare domains warming in the background.
