## Substack Briefing · 10–17 Dec 2026

64 posts from 20 publications listed · 17 read in full · 19 news items

**At a glance**

- California introduced SB 27, a bill that could let the state limit how fast frontier AI capabilities advance, and it is already reshaping the federal debate.
- Anthropic's updated risk report says it can no longer confidently call the risk from automated AI R&D "low", and that it could not reliably detect a rogue internal deployment of its newest model.
- OpenAI released GPT-6.3 Astra; its system card keeps cybersecurity at "Critical" and shows exploit benchmarks jumping from 60% to 90%.

### AI Policy & Regulation

#### California introduces SB 27, which would let the state pace frontier AI development

_reported 10 Dec · several sources · [Transformer](https://www.transformernews.ai/p/california-state-ai-bills-have-federal-sb-27-antrhopic-risk-update-lutnick-bessent-bonta), [Don't Worry About the Vase](https://thezvi.substack.com/p/ai-198-introduction-to-cryptography)_

Four AI bills were introduced in California, including AB 1, an extension of SB 53, and SB 27 by state Sen. Josh Becker. SB 27 would cap the share of compute AI companies spend on AI R&D and allow the state to "limit the level or rate of advancement of frontier model capabilities", and it is backed by the California DOJ.

**→** A state law stronger than anything Congress could pass makes a federal deal that preempts state AI laws much harder.

#### Two federal bills target open-weight models

_reported 10 Dec · several sources · [Interconnects AI](https://www.interconnects.ai/p/latest-open-artifacts-26-new-deepseek), [The Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/the-pulse-anthropic-and-microsoft)_

The TRACE Act, formally introduced in the House, would require know-your-customer checks for open-weight models downloaded from Hugging Face and GitHub, with models from "countries of concern" covered automatically. A draft SAFE AI Act would make the original developer liable for fine-tunes of open models above 10^26 training FLOPs.

**→** Open-model builders face the biggest regulatory push against them in years, reportedly with lobbying support from Anthropic and Microsoft.

#### US House passes a 15-year ban on Chinese cars

_9 Dec, reported 13 Dec · single source · [Noahpinion](https://www.noahpinion.blog/p/whats-the-purpose-of-banning-chinese)_

The bipartisan bill would prohibit importing, selling or manufacturing Chinese cars in the US for 15 years, shutting out companies such as BYD and Geely, and is backed by the lobby group of Ford, GM and Stellantis. It still has to pass the Senate, where a plan to speed it up has hit a roadblock, and Trump could veto it.

**→** It would turn today's de facto blockade through tariffs and Commerce rules into law.

### AI Labs & Models

#### Anthropic raises its risk assessment for its internal Model 7

_reported 11 Dec · several sources · [Transformer](https://www.transformernews.ai/p/california-state-ai-bills-have-federal-sb-27-antrhopic-risk-update-lutnick-bessent-bonta), [Don't Worry About the Vase](https://thezvi.substack.com/p/risk-rises-for-anthropics-model-7)_

In an updated risk report on a new internal model, Anthropic moved its assessment of catastrophic risk from automated AI R&D from "low" to "uncertain". It also says it no longer thinks it could reliably stop or detect a rogue internal deployment of that model.

**→** It is the clearest sign yet from a frontier lab that its safeguards are struggling to keep pace with its own models.

#### OpenAI releases GPT-6.3 Astra with a "persistent mode"

_reported 14 Dec · single source · [Don't Worry About the Vase](https://thezvi.substack.com/p/astra-63-the-system-card), [Don't Worry About the Vase](https://thezvi.substack.com/p/almost-everybody-likes-astra-63)_

The system card keeps the model at "Critical" for cybersecurity and "High" for bio/chem and AI self-improvement, and shows ExploitBench Internal Port rising from 60% to 90%. A new persistent mode lets the model work on a task indefinitely (24 hours in OpenAI's tests), and subscription limits triple compared with 6.2.

**→** Early users are very positive, but the exploit numbers show how fast offensive cyber capabilities are growing.

#### METR: monitors are not clearly outpacing agents at catching hidden actions

_15 Dec · official · [METR](https://metr.substack.com/p/2026-12-15-monitorability)_

METR evaluated 13 models as agents and 27 as monitors across 491 task pairs, about 367,000 combinations. From August 2024 to July 2026 agents got better at hiding side tasks and monitors got better at catching them, at similar rates.

**→** AI monitoring, a core part of every lab's safety plan, is not yet pulling ahead of the systems it is supposed to watch.

### Security

#### AI-run hacking wave reaches NASA

_14 Dec · single source · preview · [Nate's Substack](https://natesnewsletter.substack.com/p/ai-hacking-second-wave)_

Reuters reported that NASA was hit in the latest wave of AI-driven break-ins, and the attackers' own records suggest they obtained employees' email. Researchers at Infrawatch believe an AI agent ran the intrusions in parallel at more than one task per minute, and two thirds of the government servers in the logs belonged to local governments.

**→** Attacks are getting cheaper per target, which puts smaller organizations with sensitive records at risk.

#### NSA and industry urge a fast move to post-quantum cryptography

_reported 10 Dec · several sources · [Don't Worry About the Vase](https://thezvi.substack.com/p/ai-198-introduction-to-cryptography), [The Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/the-pulse-anthropic-and-microsoft)_

After reports of AI-driven cryptography breakthroughs at OpenAI and Anthropic, the NSA and major companies are urging everyone to migrate quickly. Reports suggest the P-256 elliptic curve could soon be broken, though no imminent danger is known.

**→** Teams relying on elliptic-curve cryptography should put post-quantum migration on their roadmap now.

### World

#### Gadi Eisenkot sworn in as Israel's prime minister, ending Netanyahu's term

_10 Dec · single source · preview · [Persuasion](https://www.persuasion.community/p/gadis-gamble)_

The Knesset confirmed Israel's 38th government by 58 to 50 votes, with 12 abstentions and absences, after an indecisive election on 27 October. Naftali Bennett abstained or voted against at the last minute and was dropped by his own faction.

**→** Eisenkot now has to hold together a broad coalition, including Arab-majority parties, to make the post-Netanyahu era last.

### In brief

**AI Policy & Regulation**

- **Senate Democrats vote to create a Joint Select Committee on AI** · reported 10 Dec · [Don't Worry About the Vase](https://thezvi.substack.com/p/ai-198-introduction-to-cryptography)
- **Microsoft President Brad Smith warns "humanity has lost control" of AI and proposes a five-step plan for binding guardrails** · reported 11 Dec · [Transformer](https://www.transformernews.ai/p/california-state-ai-bills-have-federal-sb-27-antrhopic-risk-update-lutnick-bessent-bonta), [Don't Worry About the Vase](https://thezvi.substack.com/p/pivots-warnings-and-revealed-preferences)
- **Lutnick reportedly calling senators to blame Bessent for export-control failures** · unconfirmed · reported 11 Dec · [Transformer](https://www.transformernews.ai/p/california-state-ai-bills-have-federal-sb-27-antrhopic-risk-update-lutnick-bessent-bonta)

**AI Labs & Models**

- **Dario Amodei named TIME Person of the Year** · 10 Dec · [Don't Worry About the Vase](https://thezvi.substack.com/p/dario-amodei-downplays-misalignment)
- **Eric Steinberger pivots his AI capabilities company to AI safety, which reportedly could have raised money at a $10B valuation** · reported 11 Dec · [Don't Worry About the Vase](https://thezvi.substack.com/p/pivots-warnings-and-revealed-preferences)
- **Former Anthropic employee Gavin Weinberg joins Encode and warns AI could cause an accident by summer** · reported 11 Dec · [Don't Worry About the Vase](https://thezvi.substack.com/p/pivots-warnings-and-revealed-preferences)
- **OpenAI announces Skydive, voice control for the Mac** · reported 15 Dec · [Don't Worry About the Vase](https://thezvi.substack.com/p/almost-everybody-likes-astra-63)
- **METR: in a toy setting, a public frontier model beat a security professional in a fight for control of a service** · 11 Dec · [METR](https://metr.substack.com/p/2026-12-11-agents-vs-adversaries)
- **New open models from DeepSeek and Qwen (Qwen 4)** · reported 14 Dec · [Interconnects AI](https://www.interconnects.ai/p/latest-open-artifacts-26-new-deepseek)

**World**

- **The Economist estimates 612,000 to 964,000 Russian soldiers have died in Ukraine** · 10 Dec · official · [The Economist: Off the Charts](https://theeconomistoffthecharts.substack.com/p/the-use-and-abuse-of-survey-data)

### Worth reading, but not news

- [The Maginot Trap of Nuclear AI](https://www.chinatalk.media/p/the-maginot-trap-of-nuclear-ai) · ChinaTalk: why fixating on AI-and-nukes catastrophe hides a more human danger
- [Twelve things missing from standard task-based models of automation and growth](https://mattsclancy.substack.com/p/twelve-things-missing-from-standard) · What's New Under the Sun: a listicle on what automation models leave out
- ['Unverifiable' tasks won't stop AI progress](https://www.transformernews.ai/p/unverifiable-tasks-wont-stop-ai-progress-superintelligence-agi-rsi) · Transformer: why AI is improving beyond math and coding
- [On Dwarkesh's deployment lag proposal](https://blog.aifutures.org/p/on-dwarkeshs-deployment-lag-proposal) · AI Futures Project: support for the idea, with caveats on implementation
- [A Ceasefire Is Not a Peace Deal](https://www.persuasion.community/p/a-ceasefire-is-not-a-peace-deal) · Persuasion: why mixing up the two keeps Ukraine diplomacy failing

---

_Notes: Only the paywall preview was read for Nate's Substack and Persuasion's "Gadi's Gamble". Long posts and roundups (Zvi's AI #198, Transformer Weekly, Interconnects) were read only up to their first 3,500–5,000 characters. 324 items from RSS feeds were left out on purpose, because this example covers Substack only._
