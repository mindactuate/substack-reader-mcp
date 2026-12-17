# I let my AI read my newsletters, so I only see what actually happened

_How I built an open-source connector that turns 36 Substacks into one honest weekly briefing, and how you can run your own in 15 minutes_

---

## The short version

If you only read one section, read this one.

- **The problem:** I subscribe to 36 Substacks and follow a handful of news feeds. In a normal week that's close to 400 posts. I can't read them all, and most of them aren't news anyway: they're essays, interviews and opinions, often very good ones, but they make it hard to spot what actually changed this week.
- **What I built:** a small server that gives Claude or ChatGPT read access to my Substack subscriptions and RSS feeds. It's called **Substack & RSS Reader MCP**, and it's free and open source.
- **What it does for me:** I ask "What's new this week?" and get a briefing of real events only, each with a date, the sources and one line on why it matters. Essays worth reading go in a separate list, so they're not lost.
- **Why you can trust it:** it runs in *your own* Google Cloud account, not on someone else's server. It can only *read* Substack. It can't like, comment or subscribe, even if a post tries to trick the AI into doing so. Under normal use it stays within Google's free tier.
- **How to get it:** one button, one script, about 15 minutes, no installation. Link at the end.

---

## Why I built it

I love Substack. That's the problem.

Over the last year my subscriptions grew from a few favorites to 36 publications, mostly about AI, policy and economics. Every morning my inbox had another dozen posts, and I had the uncomfortable feeling that I was both reading too much *and* missing the important stuff.

What I wanted was simple: once a week, someone who has read everything tells me what *happened*. Not what people think about it, not a recap of last month, just the new events, with sources, so I can decide what to read in full.

AI assistants are great at exactly that kind of reading. But they couldn't see my subscriptions. Paid posts, the feed of the 36 newsletters I chose, the custom domains some of them use: none of it was available to Claude or ChatGPT.

So I built the missing piece.

## What it looks like

Here is part of the briefing it produced this morning, from the 64 Substack posts that arrived in the last seven days:

> **Substack Briefing · 10–17 Dec 2026**
>
> 64 posts from 20 publications listed · 17 read in full · 19 news items
>
> **At a glance**
>
> - California introduced SB 27, a bill that could let the state limit how fast frontier AI capabilities advance, and it is already reshaping the federal debate.
> - Anthropic's updated risk report says it can no longer confidently call the risk from automated AI R&D "low", and that it could not reliably detect a rogue internal deployment of its newest model.
> - OpenAI released GPT-6.3 Astra; its system card keeps cybersecurity at "Critical" and shows exploit benchmarks jumping from 60% to 90%.
>
> **US House passes a 15-year ban on Chinese cars**
>
> _9 Dec, reported 13 Dec · single source · [Noahpinion](https://www.noahpinion.blog/p/whats-the-purpose-of-banning-chinese)_
>
> The bipartisan bill would prohibit importing, selling or manufacturing Chinese cars in the US for 15 years, shutting out companies such as BYD and Geely. It still has to pass the Senate, and Trump could veto it.
>
> **→** It would turn today's de facto blockade through tariffs and Commerce rules into law.

A few things I like about this format:

- **Every item has a date and a source status:** "official", "several sources", "single source" or "unconfirmed". If something rests on one newsletter quoting a rumor, I see that right away.
- **Every item links to the post it came from**, so I can check the AI's summary against the original in one click.
- **Nothing disappears silently.** Smaller news goes under "In brief", and good essays go under "Worth reading, but not news". If the AI could only read a paywall preview, it says so in the notes.

The rule behind it is one sentence long. A post counts as news only if its core can be phrased as _"On \<date\>, \<someone\> decided, published or did something."_ An essay about why AI regulation is hard doesn't pass. California introducing a bill does.

## What else it can do

The briefing is what I use most, but you can also just talk to it:

- "What's new in my Substacks this week?"
- "Summarize the latest post from Noahpinion."
- "Create a briefing for the last 7 days, focused on AI regulation, in German."
- "Which newsletters might also interest me?" (It looks at what your own subscriptions recommend.)
- "Add netzpolitik.org as a feed." (RSS feeds show up in the same briefing.)
- "Set my reading priorities: AI policy and European politics, no sports."

That last one turned out to matter more than I expected. You describe what you care about in plain words, and the assistant uses that to sort and select. No settings page, no keyword lists.

It works in Claude and in ChatGPT, on the web and in the mobile apps.

## Why it's built the way it is

I was going to give an AI access to my reading list and, through my login, to paid posts. So I made a few decisions early on that I'd want from anyone else's tool too:

**It only reads.** Towards Substack, the server can't subscribe, like, comment or post. That matters more than it sounds. An AI that reads the open web can be manipulated by text hidden in what it reads (this is called *prompt injection*). If the tool can't act, a malicious post has nothing to trigger. The only things the assistant can change are your feed list and your reading priorities.

**It runs in your own account.** There's no service in the middle that sees your subscriptions or your login. The server is built from the public code, in your own Google Cloud project, and you can read every file before you run it.

**It costs (almost) nothing.** The server only runs while it answers a request, so under normal use it stays within Google Cloud's free tier. The setup creates a budget alert at €5, and there's an optional kill switch that cuts billing automatically if anything ever goes wrong.

**It's honest about failure.** If a newsletter can't be loaded, you get an error for it instead of a briefing that quietly leaves it out. If Substack changes something, you notice right away.

## How to get your own

You need a Google account with billing turned on (Google requires it even for the free tier), and about 15 minutes.

1. **Click the "Open in Cloud Shell" button** in the [GitHub repository](https://github.com/mindactuate/substack-reader-mcp). It opens a terminal in your browser with the code and a step-by-step guide. Nothing to install.
2. **Run one command** (`./deploy.sh <your-project>`). It takes about five minutes and prints three things: a setup page, a connector URL and a token. Save the token in your password manager.
3. **Connect Substack** on the setup page. It walks you through copying your login cookie from a private browser window. This step needs a computer, not a phone, and takes about two minutes.
4. **Add the connector** in Claude (Settings → Connectors → Add custom connector) or ChatGPT (developer mode → new app), paste the URL and log in with your token.

That's it. From then on it also works in the mobile apps. In Claude, pick the `news_briefing` prompt from the + menu to get the briefing format.

## For the technically curious

If you don't care how it works, skip to the end. Otherwise:

- **MCP** (Model Context Protocol) is an open standard that lets AI assistants call tools on external servers. This server exposes tools like `get_recent_posts`, `get_posts`, `discover_publications`, `add_rss` and `set_user_priorities`, plus two prompts, `news_briefing` and `suggest_rss`. It's a small Python server built on the official MCP Python SDK.
- **Hosting:** Cloud Run with scale to zero and at most one instance. A Cloud Storage bucket mounted at `/data` holds the cache, feed list, priorities and session. The token lives in Secret Manager, and a dedicated service account can only read those secrets and that bucket.
- **Auth:** Claude can send a static `Authorization: Bearer` header. ChatGPT can't, so the server is also its own minimal OAuth authorization server: you log in by pasting the token, and the access tokens it hands out are signed with a key derived from it. Rotating the token logs out every client at once.
- **Substack access** uses the session cookie and Substack's unofficial endpoints. Requests are throttled to two per second per host, retried on 429/5xx and cached (lists for 15 minutes, recommendations for a day, full texts for a week). A weekly Cloud Scheduler job keeps the session alive.
- **Safety details:** the cookie is only ever sent to substack.com and your subscriptions' custom domains, never to feeds or other URLs, not even through redirects. Feed and page fetches block private and internal addresses (Cloud Run's metadata server, for example) and are capped at 10 MB.
- **Why the briefing format lives in a prompt:** assistants like Claude rightly ignore formatting instructions that a server sends on its own, because those count as third-party content. A prompt is something *you* choose, so its instructions count as your request. That's why you pick `news_briefing` from the menu instead of the server forcing it.
- **Long posts** like weekly roundups are read in parts, so a 100,000-character newsletter doesn't get cut off after its table of contents.

The README has every detail, including running it locally with Claude Code or Claude Desktop.

## The honest limitations

- Substack has no official API for this. The endpoints the server uses could change at any time. If they do, you'll get clear errors, and I'll try to fix it quickly.
- You copy a login cookie by hand once. Logging in by email from a server doesn't work, because Substack requires a captcha.
- Google requires a billing account, even if you never pay anything.
- The AI still makes mistakes. The links and source labels are there so you can check it, and you should.
- This is a personal project. It's not affiliated with or endorsed by Substack.

## Try it, and tell me what breaks

The code is on GitHub: **[github.com/mindactuate/substack-reader-mcp](https://github.com/mindactuate/substack-reader-mcp)**

If you set it up, I'd love to hear how it goes: what worked, what confused you, which newsletters it handles badly. Leave a comment here or open an issue on GitHub.

And if you know someone who has more Substack subscriptions than time, send them this post.
