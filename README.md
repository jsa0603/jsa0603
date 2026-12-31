# Josh Ambrose

Finance and operations leader by day, builder by night. I am a General Manager running a large convention venue P&L in the Salt Lake City area, with a Master of Accountancy behind me. In my own time I design and build software systems with AI, end to end.

My role in these projects is the one I play at work. I co-design the systems as we build them: the concepts, requirements, rules, and quality bar are mine, and the architecture evolves under my direction as the work teaches us things. Implementation is done with Muse, Meta's AI agent, working under my direction. I review the output, verify it against primary sources, and decide what ships.

## AI practice

Capabilities I use weekly, each with a working system below to point to:

- **Agentic workflow design.** Deterministic scripts gather and pre-filter; the model is reserved for judgment, verification, and writing.
- **API-driven automation.** Production integrations with the eBay Browse API, the Etsy Open API v3, applicant tracking feeds (Greenhouse, Ashby, Workday), and banking data through Plaid.
- **Verification and governance.** AI output is checked against primary sources, and pipelines carry self-checks that block bad results instead of passing them through.
- **AI cost management.** Token spend is measured per job and managed like any other budget line. One redesign pass removed an estimated 30M tokens a week of pure waste.
- **Iterative delivery.** Small loops with real QA: ship, verify, fix, repeat, with cadence matched to how fast the underlying data actually changes.

## What I am building

### Automation bridges: scripts gather, AI judges

A design pattern I developed for my own workflows. Cheap, deterministic scripts pull and pre-filter data through public APIs, and an AI agent spends its effort only where judgment matters: curation, verification, and writing.

- **[eBay bridge](https://github.com/jsa0603/ebay-bridge-showcase).** Gathers and pre-filters marketplace listings through the eBay Browse API, so the agent curates finds instead of browsing hundreds of listings by hand.
- **[Etsy bridge](https://github.com/jsa0603/etsy-bridge-showcase).** The same pattern against the Etsy Open API v3: scheduled searches with price ceilings and materials filters re-verified in code, structured JSON results committed back to the repo, and a two-part API key that lives only as Actions secrets.
- **[Jobs bridge](https://github.com/jsa0603/jobs-bridge-showcase).** Polls Greenhouse, Ashby, and Workday applicant tracking feeds, plus keyword-based discovery, and flags what changed, so tracked postings stay current without daily manual re-checking.
- **Payoff.** Replacing routine agent browsing with scripts cut an estimated tens of millions of tokens per week across my systems, while making the data fresher and more accurate.

### App development

I also design and build consumer apps end to end with AI pair-development, currently a children's reading app and a small game project, both in active development. The transferable craft is the point: product and systems design, holding one consistent art direction across hundreds of generated assets, and disciplined QA and playtest cycles where real users break the design and the design gets better. A design that reads well and a design that works well are two different things, and the loop is how you close the gap.

### Personal automation stack

Dashboards and scheduled agents for household finance, health, and family logistics, run with the same discipline I would apply at work. A weekly finance refresh is fully scripted: the script pulls banking data, computes the aggregates, and reconciles them against self-checks before anything is written, so I review a verified summary instead of raw transactions. Change detectors watch things like an insurance repair claim and stay silent for days until a status actually moves, then hand me the diff. Nothing runs more often than its data changes.

## Earlier work

The building did not start with AI. During my graduate studies at the University of Utah, a Master of Accountancy alongside a Graduate Certificate in Business Analytics, I was already writing code to automate my own work:

- [Automation](https://github.com/jsa0603/Automation): Python and R scripts I built to help with daily accounting and finance tasks.
- [Business Analytics](https://github.com/jsa0603/IS-6487-Intro-to-Bus-Analytics): R code from the business analytics certificate, mainly data analysis and visualization.
- [Process Documentation](https://github.com/jsa0603/Process-Documentation): process documentation from the same period.

Same instinct, earlier tools: find the repetitive work, script it, and spend the human hours on judgment.

## How I work with AI

- **Design and direct the system.** The concepts, requirements, rules, and quality bars are mine, and I stay in the design as it evolves.
- **Verify against primary sources,** not against the model's confidence.
- **Measure cost** the way I would any other budget line, and optimize as usage grows.
- **Iterate in small loops:** ship, review or playtest, fix, repeat.
