# Peleke Sengstacke

I build AI agents that work against real data, and I spend a lot of my time on how to keep them from doing something dumb with it. Before that I wrote two-thirds of a 24-week cybersecurity bootcamp and built the labs where students attacked and defended real systems, which ran at 40+ universities.

**Work with me:** I'm taking on audits of how teams use AI agents and LLMs, and training for the engineers who build with them. I'm also open to contract roles.

[peleke.me](https://peleke.me) · [Writing](https://peleke.me/writing) · [LinkedIn](https://linkedin.com/in/peleke) · [peleke.s@pm.me](mailto:peleke.s@pm.me)

### Watch and read

- **How to Build an Analyst:** a YouTube series that builds a data analyst agent over MCP. [Part 1](https://www.youtube.com/watch?v=IvWYZneq4j8) · [Part 2](https://www.youtube.com/watch?v=iSh0h7-joTY) · code in [analyst-starter](https://github.com/Peleke/analyst-starter)
- **Localhost won't protect your MCP server:** [short](https://www.youtube.com/shorts/isG4e2iwGIA)
- **Hand-written tutorials:** functional JavaScript on DigitalOcean, [fusion and transduction](https://www.digitalocean.com/community/tutorials/javascript-functional-programming-explained-fusion-transduction) and [partial application and currying](https://www.digitalocean.com/community/tutorials/javascript-functional-programming-explained-partial-application-and-currying)

### Templates, Quickstarts, & Tools

**Evals**

<img src="https://raw.githubusercontent.com/Peleke/gold-tinted-glasses/main/docs/figures/f2-blind-reveal.svg" alt="gold-tinted-glasses in blind mode: the reviewer picks the labels first, and only then sees the model's draft" width="600" />

- [gold-tinted-glasses](https://github.com/Peleke/gold-tinted-glasses) (`gtg`): a small local tool for checking an eval's answer key before anything gets scored against it. You decide each example under a written rubric and only then see the model's draft, and every decision is saved with who made it and which version of the rubric they used. Bun and TypeScript.
- [sia-starter](https://github.com/Peleke/sia-starter): templates for checking whether an agent actually learns (learning-check, signal-card, gold-set). Cold-run agents tested them on six public agent repos before release. MIT.

The two fit together. sia-starter's gold-set template plans which examples you'll measure on, and gtg is where a person checks their answers.

### Skills, marketplaces, security

Agents install skills the way developers install packages, and a skill is text the agent follows, so a bad one can make it do anything it has access to. Brunnr scans skills before they go in, and its worked bypass shows what a scan still misses. That gap is why Bilrost runs the agent inside its own VM.

- [Skillipedia](https://github.com/Peleke/skillipedia): browsable index of agent skills ([live](https://skillipedia.vercel.app))
- [Brunnr](https://github.com/Peleke/brunnr): security scanner and skills marketplace for Claude Code, with a [worked bypass](https://github.com/Peleke/brunnr/tree/main/exploits/glassworm-bypass) showing where scanners fall short.
- [Bilrost](https://github.com/Peleke/openclaw-sandbox): Lima VM that isolates the agent, for when hardening the agent itself isn't enough.

### Fiat Vox (book, in progress)

Fiat Vox is a book I'm writing in the open on how machines hear animal sounds, starting from phonetics and signal processing and working up to the deep learning models bioacousticians use. The current chapters train CNNs and a ResNet34 on Mel spectrograms of the Hillenbrand vowel recordings, the same kind of input BirdNET uses, and later ones point that work at whale and corvid calls.

- [Fiat Vox](https://peleke.github.io/fiat-vox/): read it online. Source: [Peleke/fiat-vox](https://github.com/Peleke/fiat-vox).

---

### How I use AI

- **Delegated to Claude:** industry-facing work in general. That covers architecture, software engineering, platform work and other solved problems I know well, plus work I need operationally but don't specialise in, such as visual assets. I set the direction and review the output.
- **Mine, disclosed pointwise:** academic work and research, including Fiat Vox; algorithms; and above all evaluations, post-training and experiment work. I write these myself, except where a page, repo or commit says otherwise.
