---
layout: default
title: "Awesome Cold Email Deliverability"
description: "Tools, docs and checks for cold email deliverability: cold email platforms, warmup tools, SPF/DKIM/DMARC, blocklists, inbox placement testing and email verification."
updated: 2026-12-08
---

# Awesome Cold Email Deliverability

Tools, docs and checks I use for setting up and running cold email infrastructure: domains, DNS, mailboxes, warmup, testing, and figuring out why things are going to spam.

I only add things I've used or tested properly. If something is outdated or you know a better option, open an issue or a PR.

Longer write-ups are in the [guides](#guides) further down.

## Contents

- [Cold email platforms](#cold-email-platforms)
- [Email warmup and deliverability tools](#email-warmup-and-deliverability-tools)
- [Sender requirements](#sender-requirements)
- [SPF, DKIM and DMARC](#spf-dkim-and-dmarc)
- [DNS and authentication checkers](#dns-and-authentication-checkers)
- [DMARC reports](#dmarc-reports)
- [Blocklists and reputation](#blocklists-and-reputation)
- [Postmaster tools](#postmaster-tools)
- [Inbox placement testing](#inbox-placement-testing)
- [Email verification](#email-verification)
- [Guides](#guides)

## Cold email platforms

For running sequences across many mailboxes, with sending limits and rotation.

- [Saleshandy](https://www.saleshandy.com/?via=senderops)
- [Instantly](https://instantly.ai/)
- [Smartlead](https://www.smartlead.ai/)
- [lemlist](https://www.lemlist.com/)

## Email warmup and deliverability tools

Warmup tools send emails between real inboxes so a new mailbox builds a normal sending history before you use it for outreach. I keep it running at a low level after campaigns start too.

- [TrulyInbox](https://trulyinbox.com/?ref=senderops) - Warmup network of 50,000+ real inboxes. Connect unlimited mailboxes on paid plans. Priced by daily warmup volume instead of per mailbox, so it gets cheaper per mailbox the more you connect.
- [Warmy](https://warmy.io?fpr=saurav-20cd13&fp_sid=senderop) - Warmup network of 1M+ real mailboxes across Google Workspace, Microsoft 365 and consumer inboxes. Topic-based warmup emails in 30+ languages. Shows inbox placement by provider, and recommends launching a mailbox once placement reaches 85-90%.
- [lemwarm](https://www.lemlist.com/product/deliverability/deliverability-setup) - lemlist's warmup.
- [MailReach](https://www.mailreach.co/) - Also has a spam test.
- [Warmup Inbox](https://www.warmupinbox.com/)

## Sender requirements

Read these before you send anything. Most "my emails go to spam" problems come back to one of them.

- [Gmail sender guidelines](https://support.google.com/mail/answer/81126) - Google's rules for sending to Gmail. The section for bulk senders (5,000+ messages a day) is where people get caught.
- [Yahoo sender best practices](https://senders.yahooinc.com/best-practices/) - Close to Google's requirements. Read it once.
- [M3AAWG published documents](https://www.m3aawg.org/published-documents) - Industry best practice papers. Dry, but a lot of the rules above started here.

## SPF, DKIM and DMARC

**Setup docs**

- Google Workspace: [SPF](https://knowledge.workspace.google.com/admin/security/set-up-spf), [DKIM](https://knowledge.workspace.google.com/admin/security/set-up-dkim), [DMARC](https://knowledge.workspace.google.com/admin/security/set-up-dmarc)
- Microsoft 365: [SPF](https://learn.microsoft.com/en-us/defender-office-365/email-authentication-spf-configure), [DKIM](https://learn.microsoft.com/en-us/defender-office-365/email-authentication-dkim-configure), [DMARC](https://learn.microsoft.com/en-us/defender-office-365/email-authentication-dmarc-configure)

**Specs, if you want the source**

- [RFC 7208](https://datatracker.ietf.org/doc/html/rfc7208) - SPF. Section 4.6.4 is the 10 DNS lookup limit.
- [RFC 6376](https://datatracker.ietf.org/doc/html/rfc6376) - DKIM.
- [RFC 7489](https://datatracker.ietf.org/doc/html/rfc7489) - DMARC.
- [RFC 8058](https://datatracker.ietf.org/doc/html/rfc8058) - One-click unsubscribe headers.

**Understanding it**

- [Learn DMARC](https://www.learndmarc.com/) - Walks through how a message gets checked, step by step. The best explainer I've found.
- [BIMI Group](https://bimigroup.org/) - Logo in the inbox. Needs DMARC at quarantine or reject. Not worth it for outreach domains.

## DNS and authentication checkers

- [MXToolbox SuperTool](https://mxtoolbox.com/SuperTool.aspx) - Quick lookups for MX, SPF, DKIM, DMARC and blocklists.
- [Google Admin Toolbox Check MX](https://toolbox.googleapps.com/apps/checkmx/) - Checks a Workspace domain's records and flags common mistakes.
- [DNS Checker](https://dnschecker.org/) - Shows whether a record has propagated across resolvers around the world. Useful right after a DNS change.
- [DKIM Validator](https://dkimvalidator.com/) - Send an email to the address it gives you and it shows if SPF and DKIM passed.
- [AppMailDev DKIM test](https://www.appmaildev.com/en/dkim) - Same idea, different report format.

## DMARC reports

- [Postmark DMARC digests](https://dmarc.postmarkapp.com/) - Free weekly summary of your DMARC reports. Enough for a few domains.
- [dmarcian](https://dmarcian.com/) - Paid. Makes sense once you manage a lot of domains.
- [EasyDMARC](https://easydmarc.com/) - Paid, with free lookup tools for SPF and DKIM.

## Blocklists and reputation

- [MXToolbox blacklist check](https://mxtoolbox.com/blacklists.aspx) - Checks an IP or domain against the common lists.
- [MultiRBL](https://multirbl.valli.org/) - Checks against a much longer list of DNSBLs at once.
- [Spamhaus reputation checker](https://check.spamhaus.org/) - IP and domain lookups, plus removal requests.
- [Cisco Talos](https://talosintelligence.com/reputation_center) - IP and domain reputation.
- [Barracuda lookup](https://www.barracudacentral.org/lookups) - Barracuda's own list, with its own removal form.

## Postmaster tools

- [Google Postmaster Tools](https://postmaster.google.com/) - Spam rate and domain reputation for mail going to Gmail. It only shows data once you send a fair volume to Gmail users.
- [Microsoft SNDS](https://sendersupport.olc.protection.outlook.com/snds/) - Data for IPs you own. Not much use if you send through Google Workspace or Microsoft 365, since those are shared IPs.

## Inbox placement testing

- [mail-tester](https://www.mail-tester.com/) - Send one email, get a score with a breakdown. A few free tests a day.
- [GlockApps](https://glockapps.com/) - Seed list test across Gmail, Outlook, Yahoo and others. Shows inbox, spam or missing for each provider.
- [MailReach spam test](https://www.mailreach.co/) - Seed list test, similar idea.

## Email verification

Bounces hurt a new domain fast. Verify every list before it goes into a sequence.

- [FairValid](https://fairvalid.com) - Verify individual addresses or bulk lists through a web app or API, with catch-all and unknown results kept separate.
- [NeverBounce](https://neverbounce.com/)
- [ZeroBounce](https://www.zerobounce.net/)
- [MillionVerifier](https://www.millionverifier.com/) - Cheap at higher volumes.
- [Bouncer](https://www.usebouncer.com/)

## Guides

Written up on the site:

- [Domains and mailboxes: how many and how to set them up](https://senderops.github.io/awesome-cold-email-deliverability/domains-and-mailboxes/)
- [DNS setup, step by step](https://senderops.github.io/awesome-cold-email-deliverability/dns-setup/)
- [Warmup: how long, and what to watch](https://senderops.github.io/awesome-cold-email-deliverability/warmup/)
- [How many cold emails per mailbox per day](https://senderops.github.io/awesome-cold-email-deliverability/sending-limits/)
- [Emails going to spam: what I check, in order](https://senderops.github.io/awesome-cold-email-deliverability/going-to-spam/)

## Disclosure

The TrulyInbox, Saleshandy and Warmy links above are affiliate links, so I may earn a commission if you sign up through them. Nothing else here is affiliated or paid. If you think a listing is biased, open an issue.

## Contributing

See [CONTRIBUTING.md](https://github.com/senderops/awesome-cold-email-deliverability/blob/main/CONTRIBUTING.md).
