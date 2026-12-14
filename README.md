<div align="center">

<img src="assets/logo.svg" alt="MOM" width="120" />

# _mom_ is retired

_She remembered everything. That turned out not to be the hard part._

</div>

> [!IMPORTANT]
> **This project has ended.** There will be no more releases, fixes or support. The code stays here under Apache 2.0 for anyone who wants to read it or fork it. The last release is [`v0.53.0-alpha`](https://github.com/momhq/mom/releases/tag/v0.53.0-alpha), and its README is [still available](https://github.com/momhq/mom/blob/v0.53.0-alpha/README.md).

## What _mom_ was

_Mom_ was a memory layer for AI coding agents (Claude Code, Codex, Pi). It watched your sessions, kept every turn in an append-only ledger, and turned them into memory the next agent could read, so you wouldn't have to re-explain your project in every new chat.

Between April and December 2026 it went through 22 releases, 1,075 commits and 32 architecture decision records, then an unreleased rewrite in Rust with a desktop app.

## What we learned

**The problem with agent memory is not storage or retrieval. It is knowing what is still true, and where to find it.**

We built the stack most memory tools build:

- SQLite with full-text search and BM25 ranking
- query relaxation
- a graph schema and memory typing
- background workers on an event bus
- an MCP server with recall tools

We learned three things the hard way:

- **Recall failed on real data.** In our own words at the time, recall "returns empty results in most real-world vaults". When it did return something, BM25 ranked unrelated memories above the one that contained the exact phrase. The fix on the table was more machinery: embeddings.
- **Plain markdown worked better.** In v0.50 we deleted all of it, and nearly half the codebase went with it. Memory became markdown files the agent reads with its own file tools. That was a clear improvement. Then we found Jake Van Clief's ICM and rebuilt the vault to follow it.
- **Who writes the memory, and when, decided its quality.** Even as an ICM vault, _mom_ wrote memory the wrong way: a separate model, after the fact, from transcript summaries, without the code in front of it. We ended up with:
  - 61 topics with near-duplicate names
  - facts that had been false for months
  - decisions cut down to 180-word summaries
  - one file holding 2,133 words of metadata around 259 words of content

In December we compared _mom_'s memory of its own repo with a project of ours that uses plain ICM and nothing else: no _mom_, no database, no vector store. In that project, the agent doing the work updates the document that owns each fact, in the same commit. We compared them on:

- who writes the memory
- whether outdated facts get corrected
- how much detail survives
- how the agent finds what it needs
- what it costs to read

The plain ICM project came out ahead on every one of them. _Mom_'s memory sat behind about 120,000 lines of Rust and 2,200 tests. The ICM project's memory was a set of markdown files and a link check.

What we would tell anyone building a "second brain" or a "company brain" for agents:

1. **Agents already know how to read files.** A folder of markdown with a routing table *is* the retrieval system. You don't need a vector store, a graph or an MCP server in front of it.
2. **Memory is written, not captured.** Capturing sessions is easy, and _mom_'s capture worked from day one. Turning a pile of transcripts into knowledge you can trust is the whole problem. A model summarizing after the fact does that badly; the agent that just did the work does it well.
3. **Decide at write time, not at read time.** A brain that indexes everything has to guess at read time what matters. ICM decides at write time: every fact has one home, and a router tells the agent where that home is.
4. **More machinery was always the proposed fix, and it never was the fix.** Our tests proved the memory was reproducible to the byte, not that it was correct.

## Use ICM instead

**ICM (Interpretable Context Methodology)** is Jake Van Clief's method. You keep folders of plain-English markdown with small routing files, and one general-purpose agent reads only what the current task needs. His short name for it is "folders over agents."

- **The paper:** [Interpretable Context Methodology: Folder Structure as Agent Architecture](https://arxiv.org/abs/2603.16021), by Van Clief and McDermott.
- **The skill:** [icm-architect](https://github.com/RinDig/icm-architect) builds a new ICM workspace, or restructures an existing folder or repo into one.
- **The videos:** [@JEVanClief](https://www.youtube.com/@JEVanClief). Start with [*Stop Building AI Agents. Use This Folder System Instead.*](https://www.youtube.com/watch?v=MkN-ss2Nl10)

This is what we use now, every day, in place of _mom_.

## Want to talk about it?

If you're setting up memory or shared context for agents (for yourself or for a team) and want guidance on doing it with ICM, or just want to compare notes, reach out: [@hermitoad on GitHub](https://github.com/hermitoad) or [LinkedIn](https://www.linkedin.com/in/vinimarino/).

Thank you to everyone who starred, forked, filed an issue or gave _mom_ a try.
