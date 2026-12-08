# Secure agent harness

A blueprint, a specification and a set of copyable files for securing the harness around AI coding agents such as Claude Code and Codex. The harness is everything around the model that decides what its tools can reach and who can approve what. This repo covers the part most setups skip: what an agent can do when it reads text someone else wrote, and what stops it.

Our own harness is not at this level yet; see the status table in section 8 of the white paper.

## Who it's for

Developers and small teams who run coding agents on real systems, especially systems that hold client data in a regulated field such as law. It assumes you already run agents with shared rules and a deploy gate, as described in part one of this series.

## What is here

| Path | What it is |
|---|---|
| `whitepaper.md` | The white paper, version 1.0: the nine layers, the controls that make them hold, how to build them, what they cost and where our own setup stands today |
| `secure-agent-harness-whitepaper-v1.0.pdf` | The same paper as a PDF |
| `spec.md` | Each control as a numbered requirement with a test |
| `template/` | Settings examples, a shared rules block, a threat model form, an MCP inventory, a worker brief and a pre-release checklist |
| `figures/` | The paper's five figures, as SVG and PNG |
| `LICENSE` | MIT |

## How to use it

Start with section 4 of the white paper. It gives the build order, names the template file for each step and the spec tests that prove it. Build everything once in one internal repo, run every test, then apply it to one client system before copying it further. A setting in a file is Implemented at most; record each test run with its actual output before you call a control verified.

Vendor features change. The paper records what we checked on December 7 and 8, 2026. Check the current docs before you rely on any setting here.

Not legal advice. No control here makes a firm compliant with professional rules or any law.

## Links

- White paper: https://alphaforgeusa.com/research/secure-agent-harness
- PDF: https://alphaforgeusa.com/research/secure-agent-harness/secure-agent-harness-whitepaper-v1.0.pdf
- Blog post: https://alphaforgeusa.com/blog/security-layer-ai-coding-setups-skip
- Part one, the white paper: https://alphaforgeusa.com/research/agent-harness
- Part one, the blog post: https://alphaforgeusa.com/blog/harness-matters-more-than-the-prompt
- Part one, the template: https://github.com/mikeelliott/agent-harness-template
