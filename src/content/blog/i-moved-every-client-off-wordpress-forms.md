---
title: "I Moved Every Client Off WordPress Forms and Built My Own. Spam Disappeared."
description: "How moving off WordPress pushed me to build submits.dev, why Jev killed our form spam, and what it means that we can ship production software like this in weeks."
pubDate: 2026-12-10
tags: ["Software", "AI", "Business"]
---

I just finished converting the last of my client websites over to my own contact form tool, [submits.dev](https://submits.dev).

The immediate result? Contact form spam across every one of those sites has essentially disappeared.

Not "reduced by half." Not "mostly caught." Basically gone.

Getting here wasn't some grand product roadmap. It happened because I finally got tired of fighting a problem that shouldn't be this hard in 2026.

## The Pain: Why Contact Forms Were Always a Headache

For years, handling contact forms for small business clients meant picking your poison.

On WordPress sites, it was a rotation of form plugins. Every few months an update would break styling, conflict with a caching plugin, or introduce a security patch you had to scramble to apply. And because WordPress is the biggest target on the internet, every form became a magnet for bots.

When I didn't want to deal with plugins, or needed something cleaner, I reached for paid tools like Typeform and Paperform. They look nice, sure, until you realize a small local business is paying $30 to $50+ a month just to collect a name, an email address, and a short message from their own website.

And neither option actually solved the real problem: spam.

To fight it, we did what everyone does. We bolted on CAPTCHAs and honeypots. Real customers (people literally trying to hand a business money) were forced to prove they weren't robots by clicking pictures of crosswalks and fire hydrants. Meanwhile, the actual junk still poured through: endless SEO pitches, offshore redesign offers, and "I noticed a few errors on your website" emails clogging up my clients' inboxes every morning.

## The Trigger: Leaving WordPress Behind

Over the last year, I've moved nearly all of my client websites off WordPress. Modern static and lightweight sites are faster, safer, cheaper to host, and don't require constant babysitting.

But once you leave WordPress, you hit an immediate question: where do the contact forms go?

I looked at the usual third-party form endpoints and SaaS tools. They were either overpriced for what they did, stuffed with features my clients would never touch, or still relied on clunky spam filters that let human-written SEO pitches walk right through the front door.

I didn't want to rip out WordPress bloat only to replace it with a stack of third-party form subscriptions. So I decided to just build my own.

## What I Built: Submits.dev + Jev

The goal for [submits.dev](https://submits.dev) was dead simple: take any plain HTML form, point it at a Submits.dev URL, and let it handle the rest.

- No WordPress plugins.
- No CAPTCHAs punishing real visitors.
- No passwords or bloated dashboards for clients to manage.

Real leads go straight to the client's inbox (and a Google Sheet if they want a clean backup log).

The real difference-maker, though, is how it handles spam.

Instead of relying on brittle keyword blacklists or annoying puzzles, every submission gets scored by Jev, a fast, lightweight decision model built specifically for narrow classification tasks rather than heavy, slow LLM chat responses.

When someone hits "Submit" on a client's site, Jev reads the actual content of the message, the form context, and the page it came from, and scores it in a fraction of a second for fractions of a penny.

Because it actually understands intent, it doesn't just catch obvious bot gibberish. It catches the polite, well-written *"Hi, I love your website, can I send you a free SEO audit?"* spam that traditional filters have always missed.

If it's junk, it gets filtered out quietly. If it's a real person asking about services, hours, or a quote, it lands straight in my client's inbox.

Across all of my client sites, the noise just stopped.

## The Wild Part: Shipping Production Software in Weeks

A few years ago, building something like Submits.dev would have been a terrible business decision.

Even for a seasoned developer, standing up a clean auth flow, reliable email delivery, Google Sheets integrations, database backups, privacy guardrails, and an intelligent spam-scoring pipeline would have taken months of evenings and weekends. You would have just sucked it up and kept paying Typeform or fighting WordPress plugins.

Today, I went from "I'm sick of this problem" to designing, building, testing, and rolling out a production-grade tool across every single client site in a matter of weeks.

That still blows my mind.

To be clear, AI doesn't magically replace knowing how software works. You still have to know how to architect a reliable system, think through privacy and security, handle edge cases, and build something clean enough that it doesn't break at 2:00 AM.

What has changed is the drag. The months of tedious boilerplate that used to stand between a good idea and a working production tool are gone. If you know what you're doing, you can build focused, rock-solid software for the exact problem in front of you, and ship it while the problem is still annoying you.

## Why This Matters for Small Businesses

This isn't really a post about contact forms. It's about where small business tech is headed.

For the last fifteen years, small businesses have been trapped in the "SaaS tax." Need a contact form? $30/month. Need a basic CRM? $150/month. Need invoicing, document collection, or simple scheduling? Another $200/month. You end up paying thousands of dollars a year for bloated, disconnected tools built for companies ten times your size, and you still spend half your week dealing with spam and manual busywork.

That era is cracking, as I wrote in [SaaS isn't dead. It just moved down a level](/blog/saas-isnt-dead).

You don't have to accept clunky plugins, endless subscription creep, or broken workflows as just "the cost of doing business" anymore. With the right builder in your corner, small businesses can run on fast, quiet, purpose-built tools that actually fit how they work, at a fraction of the old stack.

If your business website is still drowning in form spam, held together by fragile WordPress plugins, or buried under monthly software subscriptions you barely use, [book a free 30-minute Tech Stack Review](/contact) (or call/text me directly at [(385) 240-1324](tel:+13852401324)). I'm always happy to take a look and tell you straight what's worth fixing.
