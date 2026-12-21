# Peleke Sengstacke

I build AI agents that work against real data, and I spend a lot of my time on how to keep them from doing something dumb with it. Before that I wrote two-thirds of a 24-week cybersecurity bootcamp and built the labs where students attacked and defended real systems, which ran at 40+ universities.

**Work with me:** I'm taking on audits of how teams use AI agents and LLMs, and training for the engineers who build with them. I'm also open to contract roles.

[peleke.me](https://peleke.me) · [Writing](https://peleke.me/writing) · [LinkedIn](https://linkedin.com/in/peleke) · [peleke.s@pm.me](mailto:peleke.s@pm.me)

### Watch and read

- **How to Build an Analyst:** a YouTube series that builds a data analyst agent over MCP. [Part 1](https://www.youtube.com/watch?v=IvWYZneq4j8) · [Part 2](https://www.youtube.com/watch?v=iSh0h7-joTY) · code in [analyst-starter](https://github.com/Peleke/analyst-starter)
- **Localhost won't protect your MCP server:** [short](https://www.youtube.com/shorts/isG4e2iwGIA)
- **OpenClaw, more like BrokenClaw:** [opinion](https://peleke.me/writing/openclaw-more-like-brokenclaw)
- **Hand-written tutorials:** functional JavaScript on DigitalOcean, [fusion and transduction](https://www.digitalocean.com/community/tutorials/javascript-functional-programming-explained-fusion-transduction) and [partial application and currying](https://www.digitalocean.com/community/tutorials/javascript-functional-programming-explained-partial-application-and-currying)

### Templates, Quickstarts, & Tools

**Evals**

- [sia-starter](https://github.com/Peleke/sia-starter): templates for checking whether an agent actually learns (learning-check, signal-card, gold-set). Cold-run agents tested them on six public agent repos before release. MIT.

**Observability**

- [datadog-agent-cites-sources](https://github.com/Peleke/datadog-agent-cites-sources): quickstart for Claude Code with Datadog. The agent's sessions show up as traces in Datadog APM, and every decision in its pull requests links the doc section that justifies it. Runs on Vercel and Supabase.

### Agent security: Inside the Machine

I took OpenClaw apart, threat-modeled it, and found what I'd thought: A wide-open, utterly unprotected identity layer. Plain-text Markdown the agent loads verbatim into its system prompt is a considerable exposure, but remains a standard "feature" in many agentic harness configurations. [Inside the Machine](https://peleke.me/writing/inside-the-machine) is the four-article record. The same class of problem drew wider attention in October 2026, from [Forever Security](https://forever.security/blog/hijacking-ai-agents-via-downloads-folder/) and the [Cloud Security Alliance](https://labs.cloudsecurityalliance.org/research/csa-research-note-agent-instruction-file-poisoning-20261027/). You'll probably keep seeing it. 

- [Vindler](https://github.com/Peleke/openclaw): OpenClaw fork for experimenting with agent monitoring and learning
- [Bilrost](https://github.com/Peleke/openclaw-sandbox): Lima VM that isolates the agent (because properly hardening it is difficult).

### Skills, marketplaces, security

- [Skillipedia](https://github.com/Peleke/skillipedia): browsable index of agent skills ([live](https://skillipedia.vercel.app))
- [Brunnr](https://github.com/Peleke/brunnr): security scanner and skills marketplace for Claude Code, with a [worked bypass](https://github.com/Peleke/brunnr/tree/main/exploits/glassworm-bypass) showing where scanners fall short.

### Fiat Vox (book, in progress)

- [Fiat Vox](https://peleke.github.io/fiat-vox/): sound, phonetics, and DSP, working toward animal linguistics. Source: [Peleke/fiat-vox](https://github.com/Peleke/fiat-vox).

---

### How I use AI

- **Delegated to Claude:** industry-facing work in general. That covers architecture, software engineering, platform work and other solved problems I know well, plus work I need operationally but don't specialise in, such as visual assets. I set the direction and review the output.
- **Mine, disclosed pointwise:** academic work and research, including Fiat Vox; algorithms; and above all evaluations, post-training and experiment work. I write these myself, except where a page, repo or commit says otherwise.
